# Mongu - Modern Federated Virtual World Platform

## Overview

Mongu is a modern desktop application forked from OpenSim, designed for 2025 and beyond. It provides a complete 3D virtual world platform supporting both single-user exploration and federated peer-to-peer multi-user experiences for small friend groups.

## Vision

A unified, modern desktop application that combines server and viewer in a single package. Users can:
- Explore their own private 3D worlds (single-user mode)
- Host their own regions and invite friends
- Connect to friends' worlds via peer-to-peer federation
- Build and create in an immersive 3D environment

## Architecture

### Technology Stack

**Core Engine:**
- **Language:** C# / .NET 8.0
- **Database:** SQLite (embedded, file-based)
- **Server:** Forked from OpenSim standalone + Hypergrid mode
- **Configuration:** Modern .NET configuration system

**3D Viewer & UI:**
- **Engine:** Unity (C# native)
- **Rendering:** Unity's render pipeline
- **UI:** Unity UI Toolkit + Unity UI (uGUI)
- **Platform:** Cross-platform (Windows, macOS, Linux)

**Networking:**
- **Client-Server Protocol:** WebSocket with MessagePack serialization
- **Federation Protocol:** gRPC/REST (modernized Hypergrid)
- **NAT Traversal:** UPnP/NAT-PMP support

### Application Structure

```
┌─────────────────────────────────────────┐
│         Unity Desktop Application       │
│  ┌───────────────────────────────────┐  │
│  │      3D World Renderer            │  │
│  │  - Scene rendering                │  │
│  │  - Avatar animation               │  │
│  │  - Terrain, water, particles      │  │
│  │  - Camera controls                │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │      UI Layer                     │  │
│  │  - Login screen                   │  │
│  │  - Chat, inventory, friends       │  │
│  │  - Settings & federation controls │  │
│  │  - Region management              │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │   Mongu Server (Embedded)         │  │
│  │  - Scene simulation               │  │
│  │  - Physics engine                 │  │
│  │  - Scripting engine               │  │
│  │  - Asset service                  │  │
│  │  - All grid services (local)      │  │
│  │  - Federation services            │  │
│  │  - SQLite database                │  │
│  └───────────────────────────────────┘  │
│              ↕ WebSocket                │
└─────────────────────────────────────────┘
                ↕ gRPC/REST
        (Federation with peers)
```

## Key Features

### Single-User Mode
- Private world exploration
- Full creation and building tools
- No network exposure required
- Instant startup

### Multi-User Federated Mode
- Peer-to-peer architecture
- Each user hosts their own regions
- Cross-world teleportation via Hypergrid
- Friends list and invitations
- Works over LAN or internet
- Automatic NAT traversal where possible

### Core Systems
- **Scene Management:** Multiple regions in single process
- **Physics:** Integrated physics simulation (ubODE)
- **Scripting:** LSL/OSSL compatible scripting
- **Assets:** Textures, meshes, animations, sounds
- **Inventory:** Per-user inventory system
- **Persistence:** Auto-save to SQLite database

## Technical Implementation Plan

### Phase 1: Foundation
1. **Setup Unity Project**
   - Initialize Unity 2022 LTS project
   - Configure build targets (Windows, macOS, Linux)
   - Setup project structure

2. **Integrate Mongu Server**
   - Import Mongu (OpenSim fork) as C# libraries
   - Create embedding layer for Unity
   - Implement process lifecycle management
   - Configure SQLite database

3. **Protocol Design**
   - Define WebSocket message format
   - Design scene update protocol with MessagePack
   - Create IClientAPI implementation for WebSocket
   - Document protocol specification

### Phase 2: Core Integration
1. **Basic Viewer**
   - Implement camera system
   - Basic primitive rendering
   - Terrain rendering
   - Avatar representation

2. **Client-Server Communication**
   - WebSocket connection management
   - Scene state synchronization
   - Input handling (movement, camera)
   - Object interaction

3. **Basic UI**
   - Login screen
   - Main world view
   - Chat interface
   - Basic settings

### Phase 3: Feature Complete
1. **Advanced Rendering**
   - Mesh rendering (sculpts, uploaded meshes)
   - Texture system
   - Lighting and shadows
   - Particle effects
   - Water rendering

2. **Avatar System**
   - Avatar animation
   - Appearance system
   - Attachments
   - Gestures and emotes

3. **Full UI**
   - Inventory browser
   - Friends list
   - Region management
   - Object editor/building tools
   - Settings panels

### Phase 4: Federation
1. **Modernize Hypergrid**
   - Replace XML-RPC with gRPC/REST
   - Implement GatekeeperService
   - Implement UserAgentService
   - Cross-world teleportation

2. **Networking Features**
   - UPnP/NAT-PMP implementation
   - Connection status UI
   - Friend invitation system (share GatekeeperURI)
   - LAN peer discovery

### Phase 5: Polish & Release
1. **Optimization**
   - Performance profiling
   - Memory optimization
   - Scene update efficiency
   - Asset loading optimization

2. **Packaging**
   - Single-file installers
   - Auto-update system
   - First-run setup wizard
   - Default asset bundle

3. **Documentation**
   - User guide
   - Building guide
   - Federation guide
   - API documentation

## Server Architecture (Mongu Core)

### Standalone + Hypergrid Mode
All services run in-process:
- **AssetService** - Asset storage and retrieval
- **InventoryService** - User inventory management
- **SimulationDataService** - Region persistence
- **EstateService** - Estate/land management
- **UserAccountService** - User accounts
- **AuthenticationService** - Authentication
- **GridService** - Region registration
- **PresenceService** - Online/offline tracking
- **AvatarService** - Avatar appearance
- **LoginService** - Viewer login
- **FriendsService** - Friend relationships
- **GatekeeperService** - Federation gateway
- **UserAgentService** - Cross-grid user tracking

### Services Removed
- Robust.exe (enterprise grid server - not needed)
- Grid mode services (multi-server architecture)
- UserProfiles service (optional)
- MapImage service (optional)
- GridUser service (simplified)

### Database Schema
SQLite database contains:
- Regions and terrain data
- Objects and primitives (prims)
- User accounts and authentication
- Inventory items and folders
- Avatar appearance data
- Scripts and script state
- Estate settings
- Assets (textures, meshes, etc.)
- Friends relationships

## Unity Viewer Architecture

### Scene Management
- Unity scene represents Mongu region
- Dynamic object creation from server data
- Object pooling for performance
- Level of detail (LOD) system

### Rendering Pipeline
- **Primitives:** Procedural mesh generation from prim parameters
- **Sculpts:** Mesh deformation from sculpt textures
- **Meshes:** Uploaded mesh rendering
- **Terrain:** Heightmap-based terrain
- **Water:** Shader-based water plane
- **Sky:** Skybox and atmospheric effects

### Avatar System
- Humanoid rig for animations
- Blend shape system for appearance
- Attachment system for worn items
- IK for ground alignment

### Input System
- WASD movement with Unity Input System
- Mouse look camera
- Click-to-interact on objects
- Keyboard shortcuts
- Gamepad support (optional)

## Network Protocol Specification

### WebSocket Messages (MessagePack)

**Client → Server:**
```
AgentUpdate: { position, rotation, controlFlags, cameraPosition, cameraRotation }
ChatMessage: { channel, message, type }
ObjectGrab: { objectId, position }
ObjectDeselect: { objectId }
InventoryRequest: { folderId }
TeleportRequest: { regionHandle, position }
```

**Server → Client:**
```
ScenePresenceUpdate: { agentId, position, rotation, velocity }
ObjectUpdate: { objectId, position, rotation, scale, shape, textures }
ObjectKill: { objectId }
ChatReceived: { fromName, message, position }
TerrainUpdate: { heightmapData }
AvatarAppearance: { agentId, visualParams, textures, wearables }
```

### Federation Protocol (gRPC/REST)

**GatekeeperService:**
```
POST /gatekeeper/link - Link to foreign grid
POST /gatekeeper/teleport - Initiate cross-grid teleport
GET /gatekeeper/region/{uuid} - Get region info
```

**UserAgentService:**
```
POST /useragent/loginToGrid - Authenticate foreign user
GET /useragent/status/{uuid} - Check user status
POST /useragent/logout - End foreign session
```

## Configuration

### User Settings (~/AppData/Mongu/settings.json)
```json
{
  "graphics": {
    "renderDistance": 256,
    "shadowQuality": "high",
    "textureQuality": "high"
  },
  "networking": {
    "enableFederation": true,
    "publicPort": 9000,
    "useUPnP": true
  },
  "regions": [
    {
      "name": "My First Region",
      "size": 256,
      "location": { "x": 1000, "y": 1000 }
    }
  ]
}
```

### Server Config (Embedded)
- Port: 9000 (configurable)
- Database: ~/AppData/Mongu/data/mongu.db
- Assets: ~/AppData/Mongu/data/assets/
- Regions: ~/AppData/Mongu/data/regions/

## Build & Deployment

### Development Environment
- Unity 2022 LTS or newer
- .NET 8.0 SDK
- Visual Studio 2022 or Rider

### Build Process
1. Build Mongu server libraries (C#)
2. Import libraries into Unity project
3. Build Unity application for target platform
4. Package with installer (NSIS, DMG, AppImage)

### Distribution
- GitHub releases with installers
- Auto-update via built-in updater
- Version checking on startup

## Performance Targets

- **Startup Time:** < 5 seconds to login screen
- **Frame Rate:** 60 FPS minimum
- **Region Size:** Support up to 512x512m regions
- **Concurrent Users:** Optimize for 1-10 users per region
- **Memory Usage:** < 2GB for typical usage
- **Disk Space:** < 500MB installed size

## Open Questions & Future Considerations

1. **Scripting in Unity:**
   - Run LSL/OSSL scripts in server (current approach)
   - OR transpile to C# and run in Unity context?

2. **Asset Format:**
   - Continue using JPEG2000 for textures?
   - Or convert to modern formats (PNG, WebP)?

3. **Physics:**
   - Keep server-side physics (ubODE)?
   - OR use Unity physics engine?

4. **Region Complexity:**
   - Support multiple regions per instance?
   - Or simplify to single-region for v1.0?

5. **Mobile Support:**
   - Future consideration for iOS/Android?
   - Unity supports it, but UI would need redesign

## Success Criteria

### MVP (v0.1)
- ✓ Single-user mode working
- ✓ Basic 3D world rendering
- ✓ Avatar movement
- ✓ Login and logout
- ✓ SQLite persistence

### Beta (v0.5)
- ✓ Multi-user federation working
- ✓ Cross-world teleportation
- ✓ Full primitive rendering
- ✓ Chat and inventory
- ✓ Basic building tools

### Release (v1.0)
- ✓ Stable and performant
- ✓ Complete UI/UX
- ✓ Auto-update working
- ✓ Documentation complete
- ✓ Installer for all platforms

## License

Mongu is a fork of OpenSim (BSD 3-Clause License) and maintains the same license terms. Unity components follow Unity's licensing.

---

**Document Version:** 1.0  
**Last Updated:** December 19, 2025  
**Status:** Initial Design
