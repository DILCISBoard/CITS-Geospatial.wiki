_See also https://github.com/DILCISBoard/CITS-Geospatial/wiki/Related-guidelines for other related guidelines_

# FAIR Digital Object Framework

https://www.go-fair.org/today/fair-digital-framework/
    
- Beginning in August 2019 ... Guided by the FAIR Principles, it was possible to sketch a novel approach that combines the powerful features from both **Digital Objects and Linked Data** yielding the [FAIR Digital Object Framework](https://fairdigitalobjectframework.org/). The FAIR Digital Object has the potential to serve as the “center of the hourglass” for an **emerging Internet of FAIR Data and Services**. It is giving users a definite but minimal standard to build toward, yet also the freedom to choose their own implementation paths.


## Joint Statement on FAIR Digital Object Framework (2020)

https://docs.google.com/document/d/11FmDxgncy-LynQqTlvxFProW-i5Il7JBFtp7ELyztlg/edit?usp=sharing
    
- The signatories declare that they support the notion of the FAIR Digital Object Framework and**investments for its further specification and implementation**. We also support the building of an international organization to drive the specification and implementation work: (1) to determine an appropriate organizational structure for the FDO work and (2) to complete work on specification and implementations.
    - Signatories include: Barbara Magagna, **Environment Agency Austria**, 24-01-2020


## FAIR Digital Object Framework Documentation
    
- Working Draft (This version: 27 October 2022; Date of the first draft: 05 April 2020) https://fairdigitalobjectframework.org/
        
- Editor/Author: Luiz Olavo Bonino da Silva Santos (University of Twente, Leiden University Medical Center)
   - Contributors: Giancarlo Guizzardi (University of Twente), Tiago Prince Sales (University of Twente)
    
- The FAIR Digital Object Framework (FDOF) **is a framework which defines a model to represent objects in a digital environment and a mechanism to create, maintain and (re)use these objects** . The framework consists of **a predictable identifier resolution behaviour, a mechanism to retrieve the object's metadata and an object typing system**. The main goal of the FDOF is to define a set of features to provide foundational support for the FAIR principles.
        
- The question of what can be done with a given object refers to the sorts of operations that can be applied to the object. This involves the type of the object but also the context around an individual objec, including who is intending to perform the operation. For instance, a given object of an specific type my support a set of operations but someone who would like to manipulate that object may not have permission to perform some of the supported operations. Therefore, a typing system that defines operations to objects should have these definitions to both the type and individual levels. The former informs on **which operations are applicable to the type of object** and the latter deals with permissions of **who is allowed to perform these operations**.
        
- In the FDOF, the typing system reflects these concerns and provide information about:   
   - The encoding format of the digital object, e.g., JSON, XML, RDF, JPG, DOCX, etc.;
   - The type of the digital object with respect to its informational function, e.g., image, video, dataset, service, etc.;
   - The entity(ies) that are represented by the digital object, e.g., the mountain in a photo, a given protein in a protein dataset;
   - The operations that are applicable to a given type of digital object; and
   - The operations that are allowed to be performed on a specific digital object.
    
![image](https://github.com/DILCISBoard/CITS-Geospatial/assets/590385/745c5e06-4123-45c0-a853-7337c32b2ad8)



# Fair Digital Objects Forum 

https://fairdo.org/ 

- The first international conference took place 26-28 October 2022 in Leiden
- Next event: Berlin 19-21 March 2024 https://fairdo.org/fdof-summit-2024/ at the Museum für Naturkunde Berlin, Leibniz Institute for Evolution and Biodiversity Science.

## Presentations from 2022

https://fairdo.org/library/

- PID and FDO Service Provisioning in an evolving data landscape – a strategy view (Sven Bingert)
![image](https://github.com/DILCISBoard/CITS-Geospatial/assets/590385/2e8150b4-11b8-409c-9d0f-19336fba08ca)

- Standardisation and Perspectives for FDOF-DIN/ISO Collaboration https://drive.google.com/file/d/1PxbZQQi7YvIDKUPjaF6v-yW536UQLuo3/view
![image](https://github.com/DILCISBoard/CITS-Geospatial/assets/590385/77219b67-cb5e-4d58-987a-f0632917c093)

- Data Infrastructure for the Coming Decades https://drive.google.com/file/d/1HaX\_8BDbuE\_EbyeGriJEQWc7g-8htsWX/view
![image](https://github.com/DILCISBoard/CITS-Geospatial/assets/590385/d306fe12-c8cf-4296-b76a-0170f1499597)
![image](https://github.com/DILCISBoard/CITS-Geospatial/assets/590385/ac25ab59-2ede-4842-b61f-c806b0f581e6)


## References 

https://fairdo.org/references/

- Lannom, L., Koureas, D., & Hardisty, A. R. (2020). FAIR Data and Services in Biodiversity Science and Geoscience. Data Intelligence, 2(1–2), 122–130. https://doi.org/10.1162/dint_a_00034
   - http://www.handle.net/tech_manual/HN_Tech_Manual_9.pdf The **Handle System** is a comprehensive system **for assigning, managing, and resolving persistent identifiers for digital objects and other resources on the Internet.** The Handle System includes an open set of protocols, an identifier space, and an implementation of the protocols. The protocols enable a distributed computer system to store identifiers of digital resources and resolve those identifiers into the information necessary to locate and access the resources. This associated information can be changed as needed to reflect the current state of the identified resource without changing the identifier, thus allowing the name of the item to persist over changes of location and other state information.
   - https://www.doi.org/the-identifier/resources/factsheets/doi-system-and-the-handle-system
      - The **International DOI Foundation (IDF)** is a strong supporter of the Handle System® (for information see Handle.Net®) and believes it to be the best infrastructure component available today for managing digital objects. That is why **the DOI system uses the Handle System. Handles by themselves are necessary but not sufficient for the function of the DOI system**, a complete framework for managing intellectual content and facilitating electronic commerce. It is sometimes asked: “If the DOI system is based on the Handle System, why not cut out the middleman and use handles alone?” The answer is simple: “DOI® names are more than handles”.
      - Governance of the Handle System and the DOI system are independent. CNRI worked with IDF and other large Handle System users to create a new international organization, the DONA Foundation, to manage the Handle System and related Digital Object Architecture components going forward. The foundation was constituted as a non-profit organization in Geneva, Switzerland on January 20, 2014.  The DOI system is managed by the International DOI Foundation, an independent, not-for-profit, open membership organisation. The IDF has an elected Board and nominated working groups which oversee all aspects of the development and implementation of the DOI system. **CNRI is not a member of the IDF but provides services to it under commercial agreements.** These agreements also ensure continuity of the resolution service provided to IDF.
                    
- Schwardmann, U. (2020). Digital Objects – FAIR Digital Objects: Which Services Are Required? Data Science Journal, 19, 15. https://doi.org/10.5334/dsj-2020-015       
- Weigel, T., Schwardmann, U., Klump, J., Bendoukha, S., & Quick, R. (2020). **Making Data and Workflows Findable for Machines**. Data Intelligence, 2(1–2), 40–46. https://doi.org/10.1162/dint_a_00026 
- De Smedt, K., Koureas, D., & Wittenburg, P. (2020). FAIR Digital Objects for Science: From Data Pieces to Actionable Knowledge Units. Publications, 8(2), 21. https://doi.org/10.3390/publications8020021
            
