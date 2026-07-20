This project has been created as part of the 42 curriculum by bmelo.

Description

NetPractice is a foundational networking project in the 42 curriculum designed to develop a deep practical understanding of IP addressing, subnetting, and network routing.

The primary goal of the project is to solve a series of 10 increasingly complex network topology puzzles. In each level, you are presented with a simulated network containing interconnected hosts, switches, routers, and internet gateways. Some configurations are locked by the interface, and you must analyze the requirements, calculate correct addressing boundaries, and fill in the missing IP addresses, subnet masks, or static routing tables to ensure all devices can communicate seamlessly.

Features

The project is structured around 10 distinct configuration levels, each focusing on specific networking hurdles:

    Levels 1 to 3 (Basic Subnetting): Configuring simple host-to-host and host-to-router environments, focusing on standard masks and valid host IP allocation.

    Levels 4 to 6 (Routing & Gateways): Introducing multiple subnets, default gateways, and the mechanism of the next-hop router.

    Levels 7 to 8 (Advanced CIDR Blocks): Managing non-standard subnet sizes (such as /30 for point-to-point links and /18 or /25 for custom local networks) and solving IP address conflicts.

    Levels 9 to 10 (Complex Topologies & Internet Access): Resolving overlapping subnets, defining precise static routing rules alongside default paths (0.0.0.0/0), and handling external internet access simulation.

Technical Choices

    Static Routing Simulation: Instead of dynamic routing protocols (like OSPF or BGP), this project enforces manual configuration of routing tables to ensure the operator thoroughly understands the exact path a packet takes.

    Longest Prefix Match Rule: Configuration entries leverage the standard routing behavior where a router prioritizes the most specific subnet mask (e.g., /30 over /24, and /24 over /0).

    No Overlapping Constraints: Addressing spaces were mathematically segmented to prevent addressing conflicts and routing loops between distinct local networks.

Instructions

Running the Interface

The project provides a training interface to visualize and test your network topologies locally.

    Clone this repository to your local machine.

    Open your terminal, navigate to the repository root, and execute the launching script:
    ./run.sh

    Open your web browser and navigate to the local address displayed in your terminal (typically http://localhost:8080) to interact with the interface.

Exporting Configurations

    Once a level's simulation passes all validation tests (turning completely green with no loops or packet drops), click the Export button inside the interface.

    Download the generated configuration file for that specific level.

Submission Requirements

    You must submit exactly 10 exported configuration files (one per completed level).

    All 10 files must be placed directly at the root of your repository.

    Ensure the filenames match the standard naming convention expected by the correction system (e.g., level_1, level_2, ..., level_10).

Resources
Networking Concepts Studied

Completing this project requires a strong theoretical and practical grasp of core networking fundamentals, including:

    The OSI & TCP/IP Models: Understanding data encapsulation and tracking how packets transit across Network (Layer 3) and Data Link (Layer 2) layers.

    IP Addressing (IPv4): Allocating valid host addresses within strict network boundaries while discarding network and broadcast addresses.

    Subnet Masks & CIDR Notation: Calculating network sizes, network addresses, and broadcast boundaries for non-standard subnets (e.g., /18, /25, or /30).

    Routers & Switches: Distinguishing between Layer 2 switching (MAC-based local distribution within a broadcast domain) and Layer 3 routing (IP-based path determination between different networks).

    Default Gateways & Static Routing: Implementing precise next-hop routing entries and default catch-all routes (0.0.0.0/0) to forward untargeted traffic toward external networks or the Internet.
