## Class Diagram (v0)

``` mermaid
classDiagram
    direction TB

    %% ╔══════════════════════════════════════════════════════════════╗
    %% ║                        T Y P E S                           ║
    %% ╚══════════════════════════════════════════════════════════════╝

    namespace Types {

        class TransportMode {
            <<type alias>>
            WALK
            BIKE
            BUS
            SHUTTLE
            CAR
        }

        class TransportModeApi {
            <<type alias>>
            walking
            driving
            bicycling
            transit
            shuttle
        }

        class ManeuverTypeApi {
            <<type alias>>
            STRAIGHT
            TURN_LEFT
            TURN_RIGHT
            KEEP_LEFT
            KEEP_RIGHT
            MERGE
            …
        }

        class Coordinate {
            <<type>>
            +number latitude
            +number longitude
        }

        class NavigationState {
            <<const enum>>
            IDLE
            SEARCHING
            ROUTE_CONFIGURING
            NAVIGATING
        }

        class RoutePoint {
            <<interface>>
            +number x
            +number y
            +string? label
        }

        class IndoorDirectionResponse {
            <<interface>>
            +string distance
            +string duration
            +string buildingName
            +string buildingId
            +string startFloor
            +string endFloor
            +any[] steps
            +RoutePoint[] routePoints
            +string? stairMessage
        }
    }

    IndoorDirectionResponse --> RoutePoint : contains

    %% ────────────────────────────────────────
    %% FloorPlan type family
    %% ────────────────────────────────────────

    namespace FloorPlan_Types {

        class Point {
            <<interface>>
            +number x
            +number y
        }

        class Room {
            <<interface>>
            +string id
            +string name
            +string type
            +Point position
            +number width
            +number height
            +number? rotation
            +string? label
        }

        class Hallway {
            <<interface>>
            +string id
            +Point[] points
            +number width
        }

        class Waypoint_Type {
            <<interface>>
            +string id
            +Point position
            +string type
            +string[] connectedTo
            +string? roomId
        }

        class Connection {
            <<interface>>
            +string from
            +string to
            +Point[]? path
            +string type
        }

        class FloorPlan {
            <<interface>>
            +string id
            +string buildingId
            +string floorNumber
            +string name
            +number width
            +number height
            +Room[] rooms
            +Hallway[] hallways
            +Waypoint[] waypoints
            +Connection[] connections
            +number? scale
        }

        class Route {
            <<interface>>
            +Point[] waypoints
            +string? color
            +number? width
        }
    }

    FloorPlan --> Room : contains
    FloorPlan --> Hallway : contains
    FloorPlan --> Waypoint_Type : contains
    FloorPlan --> Connection : contains
    Room --> Point : position
    Hallway --> Point : points
    Route --> Point : waypoints

    %% ╔══════════════════════════════════════════════════════════════╗
    %% ║                     A P I   L A Y E R                      ║
    %% ╚══════════════════════════════════════════════════════════════╝

    namespace API {

        class outdoorDirectionsApi {
            <<module>>
            +getOutdoorDirections(origin, dest, mode) Promise~OutdoorDirectionResponse~
        }

        class indoorDirectionsApi {
            <<module>>
            +getIndoorDirections(buildingId, origin, dest, oFloor?, dFloor?) Promise~IndoorDirectionResponse~
            +getAvailableRooms(buildingId, floor?) Promise~string[]~
            +getRoomPoints(buildingId, floor?) Promise~RoomPoint[]~
            +getPointsOfInterest(buildingId, floor?) Promise~PoiItem[]~
            +getWaypoints(buildingId, floor?) Promise~Waypoint[]~
        }

        class googleCalendarApi {
            <<module>>
            +requestGoogleOAuthExchange(code) Promise~Response~
            +requestGoogleState(inclCals?) Promise~Response~
            +requestGoogleCalendars() Promise~Response~
            +requestSetGoogleSelectedCalendar(cal) Promise~Response~
            +requestGoogleLogout() Promise~Response~
        }

        class shuttleScheduleApi {
            <<module>>
            +getShuttleSchedule() Promise~ShuttleScheduleResponse~
            +getShuttleVersion() Promise~number~
        }

        class locationSearchApi {
            <<module>>
            +searchLocations(query) Promise~any[]~
        }

        class outdoorPlacesOfInterestApi {
            <<module>>
            +getNearbyPlaces(lat, lng, type) Promise~NearbyPlace[]~
            +getAllOutdoorDirectionsInfo(origin, dest) Promise~OutdoorDirectionResponse[]~
        }

        class healthApi {
            <<module>>
            +getHealth() Promise~string~
        }
    }

    %% ── API response interfaces ──

    namespace API_Interfaces {

        class OutdoorDirectionResponse {
            <<interface>>
            +string distance
            +string duration
            +string polyline
            +TransportModeApi transportMode
            +Step[] steps
        }

        class Step {
            <<interface>>
            +string instruction
            +string distance
            +string duration
            +ManeuverTypeApi maneuverType
        }

        class ShuttleSchedule {
            <<interface>>
            +string campus
            +string dayType
            +string[] departureTimes
        }

        class ShuttleScheduleResponse {
            <<interface>>
            +ShuttleSchedule[] schedules
            +number version
        }

        class NearbyPlace {
            <<interface>>
            +string id
            +string name
            +string address
            +object? location
            +number? rating
        }

        class Waypoint {
            <<interface>>
            +number x
            +number y
            +string id
        }

        class RoomPoint {
            <<interface>>
            +number x
            +number y
            +string id
        }

        class PoiItem {
            <<interface>>
            +number x
            +number y
            +string id
            +string displayName
            +string type
        }
    }

    OutdoorDirectionResponse --> Step : contains
    OutdoorDirectionResponse --> TransportModeApi : uses
    Step --> ManeuverTypeApi : uses
    ShuttleScheduleResponse --> ShuttleSchedule : contains

    outdoorDirectionsApi ..> OutdoorDirectionResponse : returns
    indoorDirectionsApi ..> IndoorDirectionResponse : returns
    indoorDirectionsApi ..> Waypoint : returns
    indoorDirectionsApi ..> RoomPoint : returns
    indoorDirectionsApi ..> PoiItem : returns
    shuttleScheduleApi ..> ShuttleScheduleResponse : returns
    outdoorPlacesOfInterestApi ..> NearbyPlace : returns
    outdoorPlacesOfInterestApi --> outdoorDirectionsApi : calls

    %% ╔══════════════════════════════════════════════════════════════╗
    %% ║                 H O O K S  /  S T O R E S                  ║
    %% ╚══════════════════════════════════════════════════════════════╝

    namespace Hooks {

        class useNavigationConfig {
            <<Zustand store>>
            +TransportMode navigationMode
            +setNavigationMode(mode) void
            +OutdoorDirectionResponse[] allOutdoorRoutes
            +setAllOutdoorRoutes(routes) void
        }

        class useNavigationInfo {
            <<Zustand store>>
            +number pathDistance
            +setPathDistance(d) void
            +number pathDuration
            +setPathDuration(d) void
        }

        class useNavigationState {
            <<hook>>
            +NavigationState navigationState
            +setNavigationState(s) void
            +boolean isIdle
            +boolean isConfiguring
            +boolean isNavigating
            +boolean isSearching
        }

        class useNavigationEndpoints {
            <<hook>>
            +Coordinate origin
            +setOrigin(c) void
            +Coordinate destination
            +setDestination(c) void
        }
    }

    useNavigationConfig --> TransportMode : uses
    useNavigationConfig --> OutdoorDirectionResponse : stores
    useNavigationState --> NavigationState : uses
    useNavigationEndpoints --> Coordinate : uses

    %% ╔══════════════════════════════════════════════════════════════╗
    %% ║             S E R V I C E S  /  U T I L S                  ║
    %% ╚══════════════════════════════════════════════════════════════╝

    namespace Services {

        class shuttleScheduleCache {
            <<module>>
            +getSchedule() Promise~DeparturesByDay~
            -getCachedSchedule() Promise~CachedSchedule~
            -setCachedSchedule(data) Promise~void~
            -refreshCacheTimestamp(cached) Promise~void~
            -isFresh(cached) boolean
            -toDeparturesByDay(resp) DeparturesByDay
        }

        class DeparturesByDay {
            <<type>>
            +Record~CampusKey, string[]~ monThu
            +Record~CampusKey, string[]~ friday
        }

        class CampusKey {
            <<type alias>>
            sgw | loyola
        }
    }

    shuttleScheduleCache --> shuttleScheduleApi : fetches via
    shuttleScheduleCache ..> DeparturesByDay : returns
    DeparturesByDay --> CampusKey : keyed by

    namespace Utils {

        class buildingIndoorMaps {
            <<module>>
            +hasIndoorMaps(buildingId) boolean
            +getAvailableFloors(buildingId) string[]
            +getBackendBuildingId(buildingId, floor?) string
            +getDefaultFloor(buildingId) string
        }

        class polylineDecode {
            <<module>>
            +decodePolyline(encoded) LatLng[]
        }

        class searchHistory {
            <<module>>
            +getSearchHistory() Promise~SearchHistoryItem[]~
            +addSearchHistory(query) Promise~void~
        }

        class SearchHistoryItem {
            <<type>>
            +string query
            +number timestamp
        }
    }

    searchHistory ..> SearchHistoryItem : returns

    %% ╔══════════════════════════════════════════════════════════════╗
    %% ║          C O M P O N E N T   H I E R A R C H Y             ║
    %% ╚══════════════════════════════════════════════════════════════╝

    namespace Component_Base {

        class ReactNativeNode {
            <<interface>>
            +render() ReactElement
            +style? StyleProp
            +children? ReactNode
        }
    }

    %% ── Map Components ──

    namespace Map_Components {

        class OutdoorMapView {
            <<component>>
            +Coordinate origin
            +Coordinate destination
            +Route route
            +render() ReactElement
        }

        class IndoorMapView {
            <<component>>
            +FloorPlan floorPlan
            +Route route
            +string currentFloor
            +render() ReactElement
        }

        class FloorSelector {
            <<component>>
            +string[] availableFloors
            +string selectedFloor
            +onFloorChange(floor) void
            +render() ReactElement
        }

        class PoiMarker {
            <<component>>
            +PoiItem poi
            +onPress(poi) void
            +render() ReactElement
        }
    }

    ReactNativeNode <|-- OutdoorMapView : implements
    ReactNativeNode <|-- IndoorMapView : implements
    ReactNativeNode <|-- FloorSelector : implements
    ReactNativeNode <|-- PoiMarker : implements

    OutdoorMapView --> Route : renders
    IndoorMapView --> FloorPlan : renders
    IndoorMapView --> Route : renders
    PoiMarker --> PoiItem : displays

    %% ── Navigation / Directions Components ──

    namespace Navigation_Components {

        class SearchBar {
            <<component>>
            +string query
            +onSearch(query) void
            +SearchHistoryItem[] history
            +render() ReactElement
        }

        class TransportModePicker {
            <<component>>
            +TransportMode selectedMode
            +onModeChange(mode) void
            +render() ReactElement
        }

        class DirectionsPanel {
            <<component>>
            +Step[] steps
            +string totalDistance
            +string totalDuration
            +render() ReactElement
        }

        class StepRow {
            <<component>>
            +Step step
            +render() ReactElement
        }

        class RouteInfoBanner {
            <<component>>
            +string distance
            +string duration
            +TransportMode mode
            +render() ReactElement
        }
    }

    ReactNativeNode <|-- SearchBar : implements
    ReactNativeNode <|-- TransportModePicker : implements
    ReactNativeNode <|-- DirectionsPanel : implements
    ReactNativeNode <|-- StepRow : implements
    ReactNativeNode <|-- RouteInfoBanner : implements

    DirectionsPanel *-- StepRow : composes
    DirectionsPanel --> Step : renders
    TransportModePicker --> TransportMode : uses
    RouteInfoBanner --> TransportMode : uses
    SearchBar --> SearchHistoryItem : displays

    %% ── Shuttle Components ──

    namespace Shuttle_Components {

        class ShuttleScheduleView {
            <<component>>
            +DeparturesByDay schedule
            +string selectedCampus
            +render() ReactElement
        }

        class CampusTabBar {
            <<component>>
            +CampusKey activeCampus
            +onCampusChange(key) void
            +render() ReactElement
        }

        class DepartureList {
            <<component>>
            +string[] times
            +render() ReactElement
        }
    }

    ReactNativeNode <|-- ShuttleScheduleView : implements
    ReactNativeNode <|-- CampusTabBar : implements
    ReactNativeNode <|-- DepartureList : implements

    ShuttleScheduleView *-- CampusTabBar : composes
    ShuttleScheduleView *-- DepartureList : composes
    ShuttleScheduleView --> DeparturesByDay : uses

    %% ── Screens (Index / Composition Roots) ──

    namespace Screens {

        class HomeScreen {
            <<screen / index>>
            +render() ReactElement
        }

        class MapScreen {
            <<screen / index>>
            +render() ReactElement
        }

        class NavigationScreen {
            <<screen / index>>
            +render() ReactElement
        }

        class ShuttleScreen {
            <<screen / index>>
            +render() ReactElement
        }
    }

    ReactNativeNode <|-- HomeScreen : implements
    ReactNativeNode <|-- MapScreen : implements
    ReactNativeNode <|-- NavigationScreen : implements
    ReactNativeNode <|-- ShuttleScreen : implements

    %% ── Screen compositions ──

    HomeScreen *-- SearchBar : composes
    HomeScreen *-- OutdoorMapView : composes

    MapScreen *-- OutdoorMapView : composes
    MapScreen *-- IndoorMapView : composes
    MapScreen *-- FloorSelector : composes
    MapScreen *-- PoiMarker : composes

    NavigationScreen *-- SearchBar : composes
    NavigationScreen *-- TransportModePicker : composes
    NavigationScreen *-- DirectionsPanel : composes
    NavigationScreen *-- RouteInfoBanner : composes
    NavigationScreen *-- OutdoorMapView : composes

    ShuttleScreen *-- ShuttleScheduleView : composes

    %% ── Screen ↔ Hook wiring ──

    NavigationScreen --> useNavigationConfig : reads
    NavigationScreen --> useNavigationState : reads
    NavigationScreen --> useNavigationEndpoints : reads
    NavigationScreen --> useNavigationInfo : reads
    MapScreen --> useNavigationEndpoints : reads

    %% ── Screen ↔ API wiring ──

    NavigationScreen ..> outdoorDirectionsApi : calls
    NavigationScreen ..> indoorDirectionsApi : calls
    MapScreen ..> indoorDirectionsApi : calls
    ShuttleScreen ..> shuttleScheduleCache : calls
    HomeScreen ..> locationSearchApi : calls
```