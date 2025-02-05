# State Management (Pinia)

This project uses **Pinia** for state management with **Vue 3 Composition API**. Pinia is a lightweight, modular, and TypeScript-compatible alternative to Vuex.

## **Important Note on Function Documentation**
Each function within the store modules is documented using **TSDoc comments**. For detailed explanations of function parameters, return values, and usage, refer directly to the corresponding TypeScript files in the `store/` directory.

For example:
- **Map-related state functions** → Check `store/map.ts`
- **Filtering state functions** → See `store/filter.ts`
- **Geoserver API state functions** → Refer to `store/geoserver.ts`

For a complete breakdown of how each function works, refer to its respective file and TSDoc comments.

---

## **Store Structure**

All Pinia stores are located in the `src/store/` directory. Each store manages state for a specific part of the application.

```
📂 store
 ┣ 📜 buffer.ts        # Manages buffer-related state
 ┣ 📜 draw.ts          # Handles drawing tools state
 ┣ 📜 filter.ts        # Manages filtering state
 ┣ 📜 geoserver.ts     # Handles Geoserver interactions
 ┣ 📜 map.ts           # Manages map-related state
 ┣ 📜 participation.ts # Manages participation-related state
```

---

## **1. Map Store (`map.ts`)**

### **Purpose:**
- Manages map state (zoom, center, active layers)
- Handles interactions with MapLibre

### **Implementation:**
```ts
import { defineStore } from "pinia";
import { ref } from "vue";
export const useMapStore = defineStore("map", () => {
    const map = ref<any>();
    const layersOnMap = ref<LayerObjectWithAttributes[]>([]);
    async function addMapDataSource(
        params: SourceParams
    ): Promise<SourceSpecification> {
        const { sourceType, identifier } = params;
        if (isNullOrEmpty(map.value)) {
            throw new Error("There is no map to add source");
        }
        if (identifier === "") {
            throw new Error("Identifier is required to add source");
        }
        if (sourceType === "geoserver") {
            if (params.layer === undefined) {
                throw new Error("Layer information required to add geoserver sources");
            }
            if (params.workspaceName === undefined || params.workspaceName === "") {
                throw new Error("Workspace name required to add geoserver sources");
            }
            if (params.sourceProtocol !== undefined || params.sourceProtocol !== "") {
                if (params.sourceProtocol === "wms") {
                    if (params.sourceDataType === "raster") {
                        map.value?.addSource(identifier, {
                            type: "raster",
                            tiles: [
                                `${import.meta.env.VITE_GEOSERVER_BASE_URL}/wms
								?REQUEST=GetMap
								&SERVICE=WMS
								&VERSION=1.3.0
								&LAYERS=${params.workspaceName}:${
    (params.layer as GeoserverRasterTypeLayerDetail).coverage.name
}
								&STYLES=
								&CRS=EPSG:3857
								&WIDTH=256
								&HEIGHT=256
								&BBOX={bbox-epsg-3857}
								&transparent=true
								&format=image/png
								&TILED=true`,
                            ],
                        });
                    }
                    if (params.sourceDataType === "vector") {
                        /**
             * @todo Add WMS Vector source handling
             */
                        // map.value.addSource(identifier, {
                        // type: "vector",
                        // tiles: [
                        // `${import.meta.env.VITE_GEOSERVER_BASE_URL}/gwc/service/wmts
                        // ?REQUEST=GetTile&SERVICE=WMTS&VERSION=1.0.0
                        // &LAYER=${params.workspaceName}:${(params.layer as GeoServerVectorTypeLayerDetail).featureType.name}
                        // &STYLE=
                        // &TILEMATRIX=EPSG:900913:{z}
                        // &TILEMATRIXSET=EPSG:900913
                        // &TILECOL={x}
                        // &TILEROW={y}
                        // &format=application/vnd.mapbox-vector-tile`,
                        // ],
                        // });
                    }
                }
                if (params.sourceProtocol === "wmts") {
                    if (params.sourceDataType === "raster") {
                        /**
             * @todo Add WMTS Raster source handling
             */
                    }
                    if (params.sourceDataType === "vector") {
                        map.value?.addSource(identifier, {
                            type: "vector",
                            tiles: [
                                `${import.meta.env.VITE_GEOSERVER_BASE_URL}/gwc/service/wmts
								?REQUEST=GetTile&SERVICE=WMTS&VERSION=1.0.0
								&LAYER=${params.workspaceName}:${
    (params.layer as GeoServerVectorTypeLayerDetail).featureType
        .name
}
								&STYLE=
								&TILEMATRIX=EPSG:900913:{z}
								&TILEMATRIXSET=EPSG:900913
								&TILECOL={x}
								&TILEROW={y}
								&format=application/vnd.mapbox-vector-tile`,
                            ],
                        });
                    }
                }
            }
        }
        if (sourceType === "geojson") {
            if (params.geoJSONSrc === undefined) {
                throw new Error("GeoJSON data required to add GeoJSON sources");
            }
            map.value?.addSource(identifier, {
                type: "geojson",
                data: params.geoJSONSrc,
            });
        }
        const addedSource = map.value?.getSource(identifier);
        if (addedSource !== undefined) {
            console.log(`Source ${identifier} added successfully`);
            return addedSource as SourceSpecification;
        } else {
            throw new Error(`Couldn't add requested source: ${identifier}`);
        }
    }

    return {
        map,
        layersOnMap,
        addMapDataSource,
        deleteMapDataSource,
        addMapLayer,
        deleteMapLayer,
        removeFromMapLayerList,
        resetMapData,
        geometryConversion,
    };
});
```

---

## **2. Filtering Store (`filter.ts`)**

### **Purpose:**
- Manages active attribute and geometry filters.
- Uses Turf.js for spatial filtering.

### **Implementation:**
```ts
import { defineStore } from "pinia";
import { ref } from "vue";
import booleanWithin from "@turf/boolean-within";
export const useFilterStore = defineStore("filter", () => {
    const appliedFiltersList = ref([]);
      async function populateLayerFilter(appliedFilters: AppliedFiltersListItem, attributeRelation: RelationTypes): Promise<any[]> {
    const expressionBlock: any[] = ["all"]
    if (appliedFilters.attributeFilters !== undefined){
      if (appliedFilters.attributeFilters.length > 0){
        const appliedFilterBlock: any[] = []
        if (attributeRelation === "AND"){
          appliedFilterBlock.push("all")
        } else {
          appliedFilterBlock.push("any")
        }
        appliedFilters.attributeFilters.forEach((filter)=>{
          if (filter.attribute.binding==="java.lang.String") {
            appliedFilterBlock.push([filter.operand, ["downcase", ["get", filter.attribute.name]], filter.value.toLowerCase()])
          } else {
            appliedFilterBlock.push([filter.operand, ["get", filter.attribute.name], parseFloat(filter.value)])
          }
        })
        if (appliedFilterBlock.length>0){
          expressionBlock.push(appliedFilterBlock)
        }
      }
    }
    if (appliedFilters.geometryFilters !== undefined){
      if (appliedFilters.geometryFilters.targetLayerSourceType === "fill"||appliedFilters.geometryFilters.targetLayerSourceType === "circle" || appliedFilters.geometryFilters.targetLayerSourceType === "line"){
        if (appliedFilters.geometryFilters.filterArray!.length>0){
          const geomFiltetExpression = ["in", ["get", appliedFilters.geometryFilters.identifier], ["literal", appliedFilters.geometryFilters.filterArray]]
          expressionBlock.push(geomFiltetExpression)
        }
      }
    }
    if (expressionBlock.length>1){
      return await Promise.resolve(expressionBlock)
    } else {
      return await Promise.resolve(expressionBlock)
    }
  }

    return {
    attributeList,
    integerFilters,
    stringFilters,
    filterNames,
    allowedBindings,
    allowedIDBindings,
    appliedFiltersList,
    addAttributeFilter,
    removeAttributeFilter,
    addGeometryFilter,
    removeGeometryFilter,
    createGeometryFilter,
    populateLayerFilter
  };
});
```

---

## **3. Geoserver Store (`geoserver.ts`)**

### **Purpose:**
- Fetches metadata and feature attributes from GeoServer.
- Retrieves bounding boxes and workspace layers.

### **Implementation:**
```ts
import { defineStore } from "pinia";
import { ref } from "vue";
export const useGeoserverStore = defineStore("geoserver", () => {
  const layerList = ref<GeoserverLayerListItem[]>();
  const workspaceList = ref<WorkspaceListItem[]>();    
  async function getLayerList(
    workspaceName?: string
  ): Promise<GeoserverLayerListResponse> {
    let url = new URL(`${import.meta.env.VITE_GEOSERVER_REST_URL}/layers`);
    /* eslint-disable */
    if (workspaceName) {
      url = new URL(
        `${
          import.meta.env.VITE_GEOSERVER_REST_URL
        }/workspaces/${workspaceName}/layers`
      );
    }
    const response = await fetch(url, {
      method: "GET",
      redirect: "follow",
      headers: new Headers({
        "Content-Type": "application/json",
        Authorization: `Basic ${auth}`,
      }),
    });
    return await response.json();
  }

  return {
    pointData,
    layerList,
    workspaceList,
    getLayerList,
    getWorkspaceList,
    getLayerInformation,
    getLayerDetail,
    getGeoJSONLayerSource,
    getLayerStyling
  };
});
```

---

## **4. Participation Store (`participation.ts`)**

### **Purpose:**
- Handles user participation in campaigns.
- Communicates with the Django backend for participation data.

### **Implementation:**
```ts
import { defineStore } from "pinia";
import { ref } from "vue";
export const useParticipationStore = defineStore("participation", () => {
    const campaigns = ref([]);
    
    function populateCampaignList(): void {
        getActiveCampaigns().then((campaigns) => {
            activeCampaigns.value = campaigns;
        }).catch((error) => {
            console.error(error);
        });
    }

    return {
        feedbackOnProgress,
        feedbackStep,
        sendFeedback,
        isLocationSelected,
        isCampaignRated,
        locationSelectionOnProgress,
        pointOfInterest,
        startCenterSelection,
        cancelCenterSelection,
        finishCenterSelection,
        selectedDrawnGeometry,
        addToSelectedDrawnGeometry,
        removeFromSelectedDrawnGeometry,
        createSelectedGeometryGeoJSON,
        createSelectedAreasTempLayer,
        updateSelectedAreasTempLayer,
        deleteSelectedAreasTempLayer,
        resetSelectedAreas,
        drawMode,
        getCampaignDetail,
        getActiveCampaigns,
        activeCampaigns,
        populateCampaignList
    };
});
```

---

## **Best Practices for Pinia**
- **Use the Composition API** with `defineStore` for better reactivity.
- **Keep state reactive** using `ref`.
- **Define actions as functions** inside the store.
- **Use Pinia DevTools** for debugging state changes in Vue DevTools.

For more details, refer to the **[Vue 3 Pinia documentation](https://pinia.vuejs.org/)**.

