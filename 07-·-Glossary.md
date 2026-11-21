| Term | Definition |
| :--- | :--- |
| Assembly | An element that groups other elements (assemblies or parts) and is not bought as one item. Designed (constructed) by industry partner engineers.|
| Assembly group | a functional unit of a product, made of assemblies |
| Author | The person who contributed a knowledge item, identified by a manually entered name rather than a registered user account. |
| Base frame | The assembly that carries the machine (frame, table). |
| Basic user | User role that searches machines, assemblies and parts and asks questions about them. |
| Bill of materials | List of all items of an assembly with quantities, split into manufactured/reworked parts, purchased parts, DIN/ISO parts and other. Industry partner derives it from Inventor into Excel. |
| Body | A separate geometry inside one part, split out so it can move in a simulation (e.g. robot axes in a workspace check). Not an element of its own. |
| BOM position | One line in a bill of materials. A purchased assembly takes one position; a sub-assembly takes a range of positions. |
| CAD file | A 3D model file of one machine. Always exactly one machine per file;|
| CAD import | Uploading a CAD file and turning it into a machine with its element structure in the knowledge base. |
| Change part | A workpiece-specific part or tool exchanged when the machine switches to another workpiece (e.g. gripper jaws).|
| Contributor | user role that provides and confirms knowledge |
| Counter number | Type code + counter identify the machine design. |
| Creator | User role that imports CAD files, administers the knowledge base, works with domain experts and enriches metadata for findability. |
| Cycle time | Time the machine needs per workpiece; determines throughput. |
| Design | process of development of a new product or a retrofit |
| Design engineer | Industry partner engineer who designs machines in CAD and holds the knowledge the product captures. |
| Design reuse | Taking an existing assembly or part into a new machine by copy-paste. The copy may keep its old ID or get a new one; there is no central library reference. |
| Domain expert | Person with engineering knowledge about a machine (usually its design engineer) whose knowledge is captured. |
| Drawing | 2D technical drawing derived from the 3D model (.idw). Not an input for the product. |
| Drawing number | Industry partner identifier of an assembly or part: type code + counter + plant letter + variant number + G-number. |
| Duplicate linking | Marking two elements in different machines as the same physical design despite different IDs. Industry partner rates it 'the last 0.5%'. |
| Electrical BOM | BOM of the electrical design (control cabinet, terminals, cables, switches). No item may appear in both BOMs. |
| Element | Any item in the structure of a machine: the machine itself, an assembly or a part. Every element belongs to exactly one machine. |
| Element grouping | Showing identical occurrences of a part or assembly (same ID apart from the occurrence number) as one group, so knowledge is entered once. |
| Engineering knowledge | Human know-how about why a machine, assembly or part was designed the way it is (requirements, reasons, constraints, lessons learned). Not contained in CAD data. |
| Engineering Knowledge Advisor | Our product: a tool that imports CAD files into a knowledge base, lets engineers attach engineering knowledge to elements, and makes machines and knowledge searchable and answerable by chat. |
| External service provider | External design firm that creates CAD data for industry partner under the same guideline. |
| Function tag | A short label on a module saying what it does (was "label"). |
| Functional assembly | An assembly that fulfils one function of the machine (e.g. robot, gripper station). |
| Gauge | Inspection equipment that checks workpieces. Drawing numbers start with L, J or Y. Out of scope for the current product. |
| Global rules | General engineering rules, standards, regulations or design guidelines that apply across multiple machines or assemblies rather than to one specific element. |
| Guarding | The safety enclosure assembly (fences, doors, housing). |
| Hierarchy-based classification | Deciding whether an element is machine, assembly or part from its position in the structure (and from 'bought as one item'), not from its ID. Default rule, because naming schemes differ between sites. |
| Inventor assembly file | Autodesk Inventor file of an assembly (.iam). Industry partner Nuremberg's native assembly format. |
| Inventor part file | Autodesk Inventor file of one part (.ipt). Holds the part's iProperties. |
| Inventory number | ID that ties the overview assembly to one physical machine (or project number if no inventory number exists). |
| iProperties | Metadata fields stored in Inventor files that feed the BOM: material, part number, description, order no./dimensions, comment/manufacturer, spare part, wear part. |
| JT file | Lightweight 3D visualisation/exchange format, listed in the brief as an input format. |
| Knowledge | engineering decisions, specifications, availability of data, reusability, etc. |
| Knowledge base | All imported machines, their structures and the knowledge items attached to them. |
| Knowledge bucket | A category of engineering knowledge about a machine. Industry partner example uses 8: product size, cycle time, product variance, production environment, manufacturing processes, process flow, safety aspects, user experience. |
| Knowledge database | a database that hosts the captured knowledge, connected to the respective assembly group(s) |
| Knowledge graph | Storage of elements, knowledge and their links for retrieval by the LLM. |
| Knowledge item | One piece of engineering knowledge attached to exactly one element of one machine. Free text with a single type for now; always has an author; not versioned. |
| Leaf | An element without child elements in the CAD structure. Every leaf is a part, but not every part is a leaf (see Purchased assembly). |
| Machine | The complete piece of production equipment described by one CAD file. It is the top element of the structure and is represented by the overview assembly. Two physically identical machines are still two machines (machine number 001, 002). |
| Machine structure | The tree of elements of one machine: machine at the top, assemblies in between, parts at the leaves. Depth is not fixed; an assembly can contain only parts or further sub-assemblies. |
| Machine-scoped knowledge | Rule that a knowledge item applies only to the concrete machine it was entered for, even if the same assembly or part exists elsewhere, because the reason for using it can differ. |
| Main assembly | The assembly that represents one functional unit of the machine as a whole; Must not contain reference parts, workpieces or adjacent assemblies. |
| Manufactured part | A part designed by industry partner and made to drawing (in-house or by a supplier). Includes reworked bought parts. |
| Manufacturer code | Short code for the manufacturer in the parts list (e.g. SIE, RIT, HAR, MURR, FES, PXC, BECK - likely Siemens, Rittal, Harting, Murrelektronik, Festo, Phoenix Contact, Beckhoff). |
| Mechanical BOM | BOM of the mechanical design. Includes electrical components mounted directly in mechanical assemblies (sensors, motors, cable chains). |
| Metadata enrichment | Adding descriptive data (names, tags, properties) to elements to make them findable. |
| Module | Term used by industry partner in the meeting for an assembly directly below the machine. |
| Naming-based classification | Using drawing-number rules to confirm or correct the hierarchy-based classification, e.g. when parts are missing from an upload. Nuremberg only. |
| Occurrence number | Suffix ':1', ':2' ... that numbers multiple placements of the same part or assembly in a CAD model. Identical occurrences share the ID before the colon. |
| One-off solution | A machine designed for one customer/use case by adapting existing designs. The use case the product supports. |
| Order number | The supplier's catalogue number used to buy a purchased part. |
| Overview assembly| The top assembly of a CAD file; the machine's table of contents. Each physical machine has its own, so it is the anchor for machine-specific knowledge. |
| Part | An element that is not broken down further in the machine structure: either a leaf of the tree, or something bought as one item even if its CAD model contains several bodies (purchased assembly). Whether it is made, bought or standard is recorded as its sourcing type, not in the term. |
| Plant letter | Letter identifying the industry partner site. |
| Process flow | The sequence of steps the machine and operator perform per workpiece. |
| Procurement parts list | Purchasing view of a BOM: order number, type number, manufacturer, supplier, order status and compliance columns (REACH, SVHC, CAS, SCIP). The sample is electrical and contains no drawing numbers, so it cannot be linked to the CAD structure by ID. |
| Product | special machinery |
| Product variance | How much the workpieces handled by one machine differ in geometry and size. |
| Production environment | Physical conditions and constraints of the machine: enclosure, footprint, weight, transportability, media, dust. |
| Production equipment | Everything industry partner designs to produce workpieces: machines, fixtures, tools and gauges. Broader than Machine. |
| Production line | A chain of machines (stations) that together produce a workpiece. A line is not modelled in one CAD file. |
| Purchased assembly | A purchased part that consists of several pieces but is ordered with one number and takes one BOM position (e.g. a robot). Treated as a part, not as an assembly. |
| Purchased part | A catalogue item bought from a supplier with an order number (e.g. KUKA robot, Siemens switch). |
| Reference solution | An existing machine used as a starting point for a new one-off solution. |
| Search | Finding machines, assemblies, parts and knowledge items by name, metadata or content. |
| Searcher | user role that searches and asks questions |
| Sequence number | 3-digit number after the last underscore in a file name. |
| Setup part | Machine-specific part used to set up or adjust the machine. Not a gauge. |
| Sourcing type | Attribute of a part saying how it is obtained: manufactured, purchased or standard part. Matches the sections of the industry partner BOM. |
| Standard part | A standardised DIN/ISO part (screw, pin, nut) taken from the Cadenas library. Has no industry partner drawing number. |
| Station | See Machine. Industry partner uses 'station' for a machine within a production line (e.g. 'station 85'). |
| STEP file | Neutral 3D CAD exchange format (.stp/.step). Format of the example machine industry partner provided. |
| Sub-assembly | An assembly built into another assembly. Industry partner limits nesting of sub-assemblies to one level, but the team must accept any depth. |
| Sub-module | Any assembly between a module and a part. |
| Teamcenter | Siemens PLM database; mentioned by industry partner as a possible future solution for unique part IDs. |
| Vault | Autodesk Vault, industry partner Nuremberg's product data management system where released CAD data is stored. |
| Where-used search | Finding all machines that contain an element with the same ID. Planned for later. |
| Working assembly | An assembly built only for function or collision analysis, combining existing main/sub-assemblies. Not a real part of the machine structure; the CAD import should ignore it to avoid duplicate branches. |
| Workpiece | What the machine produces or processes. Workpiece models are in the CAD file for reference but are not part of the machine. |