# Hi, I'm Angel

Technology professional with 15+ years in enterprise environments from COBOL roots to Python automation, DevOps platform builds, and AI/ML graduate work at UT Austin.

## Past Projects
### Network Topology Visualization Platform

This project is a full-stack network discovery and visualization platform designed to dynamically map enterprise network infrastructure and present it through an interactive, web-based interface. It was built to bridge the gap between raw network data collection and intuitive, decision-ready visualization for engineers and stakeholders.

#### Overview

The system connects to network devices, extracts topology and configuration data, processes relationships between nodes, and renders an interactive topology map in the browser. It supports multi-region environments and provides a scalable framework for network visibility, analysis, and troubleshooting.

#### Key Capabilities
	•	Automated Network Discovery
	•	Uses SSH-based connections (via Netmiko) to collect live device data
	•	Supports concurrent data collection using threading for performance at scale
	•	Filters and normalizes device types to ensure clean, usable datasets
	•	Topology Modeling
	•	Structures network relationships into node and edge datasets
	•	Stores and manages data using a PostgreSQL backend with SQLAlchemy ORM
	•	Defines clear entity relationships (sites, nodes, connections) for extensibility
	•	Interactive Visualization
	•	Builds dynamic network graphs using NetworkX and PyVis
	•	Generates browser-based visualizations with device-specific icons and metadata
	•	Supports region-based filtering to isolate and analyze specific network segments
	•	Web Application Interface
	•	Flask-based frontend for user interaction
	•	Allows users to select regions and generate topology maps on demand
	•	Provides a simple, responsive UI for non-technical stakeholders
	•	Credential & Configuration Management
	•	Secure, modular credential loading system
	•	Environment-agnostic design to support different deployment contexts

#### Technologies Used
	•	Python (core application logic)
	•	Flask (web framework)
	•	NetworkX + PyVis (graph modeling and visualization)
	•	SQLAlchemy + PostgreSQL (data persistence)
	•	Netmiko (network device communication)
	•	Pandas (data processing)
	•	Concurrent Futures / Multiprocessing (performance optimization)
