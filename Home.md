Welcome to the **SPADE Project Explorer** wiki!

# SPADE Project Explorer

## About SPADE
**SPADE** or the **Spatial Data Analysis Explorer** is a full-featured webGIS application built with [GeoNode](https://github.com/GeoNode/geonode)—an open source geospatial content management system.

## About Project Explorer
**Project Explorer (PE)** is a simple interface to SPADE for non-technical users or users without any GIS backround for doing basic mapping tasks with projects data. It is designed to have an intuitive interface that allows its user to perform a well-defined set of tasks—such as filtering and styling projects based on their attributes—without needing to interact with SPADE’s more complicated interfaces.

**Project Explorer is not a full-featured webGIS**. It is not designed for advanced or complex use cases or to duplicate the features that are already available in SPADE.

### Design and Development Principles
#### We want Project Explorer to have a simple, minimal, and clearly-defined set of features that it does well.
The purpose of PE is to provide an easy-to-use interface for non-technical and non-GIS users to map projects data. PE’s features should be deliberately selected to serve its intended purpose and specifically address the needs of its target audience. Emphasis should be placed on incorporating and prioritizing only the features that will allow PE to fulfill its designated purpose and provide optimal value to its users. **Feature bloat—or having features for the sake of having them—should be avoided.**

#### We want to limit redundant features between Project Explorer and SPADE. 
Being built on GeoNode, SPADE already has features that allow it to do complex and sophisticated webGIS. PE is not designed to recreate or provide all of these features in its interface. To maintain simplicity and to avoid redundancy, it is recommended to refrain from incorporating into PE complex functionalities and features that already exist in SPADE such as the ability to add new layers dynamically, geotagging new projects, or editing the projects data. The same is true for features that provide custom or complex analysis and assessment (e.g. climate risk assessment, cost estimation mapping). These should either be directed to the existing SPADE functionality (e.g. Layers, Maps) or developed as separate specialized tools. This approach ensures a clear delineation between PE and SPADE’s features and promotes a streamlined and efficient developer and user experience.

#### We want to decouple the functionalities of Project Explorer and SPADE as much as possible.
PE should serve primarily as an interface or viewer for data that already exists in SPADE. As such, it is recommended that the data management tasks—editing the projects, geotagging, etc.—be delegated to SPADE instead of being incorporated into PE. This way, we can take full advantage of SPADE’s robust data management capabilities while PE can focus on providing an intuitive user experience for mapping and exploring ADB Project data.



