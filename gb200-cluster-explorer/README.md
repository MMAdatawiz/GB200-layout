# GB200 NVL72 Two-Rack Cluster Explorer

A self-contained, interactive HTML explainer for a conceptual two-rack NVIDIA GB200 NVL72 data-center deployment. It illustrates the network path from an ISP handoff, rack internals, and the facility power and liquid-cooling paths.

## Run locally

No build step, package manager, server, or external JavaScript library is required.

1. Download or clone this repository.
2. Open `index.html` in a modern desktop browser (Chrome, Edge, Firefox, or Safari).
3. Select **System Overview**, **Network Path**, **Rack Internals**, or **Power & Cooling**.
4. Select components in the diagram to inspect their role, connections, placement, and example manufacturers/product families.

## Publish with GitHub Pages

1. Create a new GitHub repository and upload `index.html` and this `README.md` to the repository root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Wait for the Pages deployment to complete. The site will be available at the URL shown in the Pages settings.

## What is represented

- **Network:** ISP/carrier handoff, fiber patching, edge/border routing, data-center fabric, scale-out links, and host NIC/DPU connectivity.
- **Compute:** two GB200 NVL72 rack concepts, compute trays, Grace CPUs, Blackwell GPUs, NVLink switching, and rack-level integration.
- **Power:** facility UPS/switchgear, distribution, A/B feeds, rack power shelves, and power distribution.
- **Cooling:** facility water, coolant distribution units (CDUs), supply/return manifolds, and direct-to-chip liquid cooling concepts.
- **Vendor examples:** illustrative manufacturers and product families are shown as candidates for relevant roles. Examples can include Arista, Nokia, Cisco, Juniper, NVIDIA, Ingrasys, Vertiv, Schneider Electric, Eaton, and ABB, depending on the component category.

## Important technical and procurement notes

- This is an **educational topology and visualization**, not a construction package, rack elevation, bill of materials, or validated engineering design.
- The cabinet drawing is schematic. Actual GB200 NVL72 rack layouts, port maps, cable counts, power architecture, coolant interfaces, and service clearances depend on the selected OEM/system configuration and site design.
- Each GB200 NVL72 rack is a 72-GPU NVLink domain. Two racks do **not** automatically form one 144-GPU NVLink domain; cross-rack communication uses the scale-out network and its configured fabric.
- Vendor names are examples, not endorsements or confirmation of compatibility, availability, or a specific deployed bill of materials. Confirm exact models, optics, speeds, software, support, and interoperability with the relevant vendors and system integrator.
- Ingrasys is represented as an AI infrastructure OEM/ODM and system integration candidate, not as a generic substitute label for a carrier router manufacturer.
- The animated paths explain service flow and are not to scale. They do not represent exact physical cable routes or hydraulic/electrical engineering calculations.

## Repository contents

```text
.
├── index.html   # Interactive standalone explorer
└── README.md    # This guide
```

## License

The visualization source in this repository is provided under the MIT License; see `LICENSE`. Product names and trademarks belong to their respective owners. The license does not grant rights to third-party trademarks or vendor documentation.
