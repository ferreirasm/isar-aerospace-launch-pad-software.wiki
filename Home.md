# Spectrum Launch Health Monitor - a test to the Selective Process of Isar Aerospace

Spectrum Launch Health Monitor is a interface developed in React using Typescript and it is capable to show the data about rocket health during their launch. Next sections, explain more about the funcionalities implemented in the interface and the code structure and organization.

## Functionalities

The interface is divided in two versions, the assignment A and the assignment B. Theses versions are very similar but the assignment B have some improvements.

### Assignment A
In the assignment A version, user can see informations about temperature, trajectory, altitude, velocity and status message. Theses informations are statics and it is necessary that user refresh data using the button "Update Data" to receive new information about the Spectrum health.

https://github.com/ferreirasm/isar-aerospace-launch-pad-software/tree/feature/assignment-a

### Assignment B
In the assingnment B version, user can see informations about temperature, trajectory, altitude, velocity and status message in realtime. Theses informations are dynamics and they change every second. User can correct the Spectrum trajectory when they start a descending trajectory, to this the user has to interect with a pop-up in the screen. The pop-up only opens when the trajectory change from ascending to descending.

https://github.com/ferreirasm/isar-aerospace-launch-pad-software/tree/feature/assignment-b

## Architecture

To facilitate the maintenance, the organization and the comprehension of the code. The interface architecture is divide in following folders, Feature, Models, Service and shared.

### Feature
The folder Feature include all funcionalities responsible to sctructure the interface visualization and user interaction. In this project we have three subfolder, responsible to separate the main components, they are:
  * Home
  * Sidebar
  * Content

### Models
The folder Models include all models of data structure to be received or send by interface. In this project we have:
  * LaunchDataModel.ts
  * VelocityModel.ts

### Service
The folder Service include all services files responsible to connect the interface to API by requests. In this project we have only one service:
  * LaunchDataService.ts 

### shared
The folder shared include icons and global component that can called for any feature. In this project we have two subfolders that separate icons and components:
 * icons
 * components
