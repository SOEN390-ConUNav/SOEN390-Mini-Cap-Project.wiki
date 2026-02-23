## Class Diagram (v0)

``` mermaid
classDiagram
direction LR

%% ===================== RN abstraction =====================
class ReactNativeNode {
  <<interface>>
  +render(): React.ReactNode
}

class ReactNativeComponent {
  <<abstract>>
  +props: object
}
class ReactNativeScreen {
  <<abstract>>
  +routeParams: object
}

ReactNativeComponent ..|> ReactNativeNode
ReactNativeScreen --|> ReactNativeComponent

%% ===================== Core hooks/state =====================
class UseNavigationStateStore {
  +navigationState: NavigationState
  +setNavigationState(state): void
  +isIdle: boolean
  +isConfiguring: boolean
  +isNavigating: boolean
  +isCancellingNavigation: boolean
  +isSearching: boolean
}

class UseNavigationConfigStore {
  +navigationMode: TransportMode
  +allOutdoorRoutes: OutdoorDirectionResponse[]
  +setNavigationMode(mode): void
  +setAllOutdoorRoutes(routes): void
}

class UseNavigationInfoStore {
  +pathDistance: string
  +pathDuration: string
  +isLoading: boolean
  +setPathDistance(v): void
  +setPathDuration(v): void
  +setIsLoading(v): void
}

%% ===================== Screens (index composition roots) =====================
class RootLayout {
  +wrapWithGestureHandler(): ReactNode
  +wrapWithBottomSheetProvider(): ReactNode
}
class HomePageIndex {
  +campus: "SGW"|"LOYOLA"
  +region: Region
  +toggleNavigationInfoState: "maximize"|"minimize"
  +toggleNavigationHUDState: "maximize"|"minimize"
  +showEnableLocation: boolean
  +handleSelectLocation(coord): Promise~void~
  +onPressDirections(): Promise~void~
  +handleCancelTrip(): void
  +handleResumeNavigation(): void
}
class IndoorNavigationIndex {
  +buildingId: string
  +floor: string
  +selectedStartRoom: string
  +selectedEndRoom: string
}
class ShuttleInfoIndex {
  +campus: string
  +showFullSchedule: boolean
}
class SettingsIndex {
  +renderSettingsOptions(): ReactNode
}

RootLayout --|> ReactNativeScreen
HomePageIndex --|> ReactNativeScreen
IndoorNavigationIndex --|> ReactNativeScreen
ShuttleInfoIndex --|> ReactNativeScreen
SettingsIndex --|> ReactNativeScreen

%% ===================== Core reusable components =====================
class SearchBar {
  +placeholder: string
  +isConfiguring: boolean
  +isNavigating: boolean
  +isCancellingNavigation: boolean
  +originLabel: string
  +destinationLabel: string
  +navigationInfoToggleState: string
  +navigationHUDToggleState: string
  +navigationHUDStep: Step
  +onPress(): void
  +onBack(): void
  +onSwap(): void
}
class NavigationBar {
  +destination: string
  +isCancellingNavigation: boolean
  +navigationInfoToggleState: string
  +navigationHUDToggleState: string
  +navigationHUDStep: Step
  +shouldShowHudTopExt(): boolean
}
class NavigationInfoTopCombined {
  +destination: string
  +showInfoExtended: boolean
  +showHudExtended: boolean
  +hudStep: Step
  +renderHeader(): ReactNode
  +renderInfoExtended(): ReactNode
  +renderHudExtended(): ReactNode
}
class NavigationConfigView {
  +durations: OutdoorDirectionResponse[]
  +visible: boolean
  +onClose(): void
  +onGo(): void
  +getDurationForMode(mode): string
  +getSelectedDuration(): string
}
class NavigationDirectionHUDBottom {
  +visible: boolean
  +steps: Step[]
  +onClose(): void
  +onSnapIndexChange(index): void
  +expanded: boolean
  +toggleExpanded(): void
}
class NavigationInfoBottom {
  +visible: boolean
  +onClose(): void
  +onPressAction(): void
  +onSnapIndexChange(index): void
}
class NavigationCancelBottom {
  +onOpenSettings(): void
  +onConfirmCancel(): void
  +onResumeNavigation(): void
}
class NavigationCancelButton {
  +icon: IoniconName
  +variant: "default"|"danger"
  +size: number
  +testId: string
  +onPress(): void
}
class BottomDrawer {
  +visible: boolean
  +snapPoints: string[]|number[]
  +initialSnapIndex: number
  +handleMode: "dismiss"|"toggle"
  +useModal: boolean
  +onClose(): void
  +onPressAction(): void
  +onSnapIndexChange(index): void
  +presentOrDismissByVisibility(): void
  +toggleSnapIndex(): void
}
class SearchPanel {
  +visible: boolean
  +onClose(): void
  +onSelectLocation(coord): void
}
class FloatingActionButton {
  +onPress(): void
}
class CampusSwitcher {
  +value: "SGW"|"LOYOLA"
  +onChange(campus): void
}
class DirectionPath {
  +destination: NamedCoordinate
  +renderPolyline(): ReactNode
}
class BuildingPopup {
  +buildingId: string
  +onDirections(): void
  +onIndoorMaps(): void
}
class UpcomingEventButton {
  +onRequestDirections(locationText): void
  +onOpenEventDetails(payload): void
}
class EventDetailsPopup {
  +visible: boolean
  +title: string
  +detailsText: string
  +onDirections(): void
  +onChangeCalendar(): void
  +onLogout(): void
}
class NavigationTransportCard {
  +mode: TransportMode
  +duration: string
  +isSelected: boolean
  +onSelect(): void
}
class NavigationPathRow {
  +duration: string
  +handleGo(): void
}

SearchBar --|> ReactNativeComponent
NavigationBar --|> ReactNativeComponent
NavigationInfoTopCombined --|> ReactNativeComponent
NavigationConfigView --|> ReactNativeComponent
NavigationDirectionHUDBottom --|> ReactNativeComponent
NavigationInfoBottom --|> ReactNativeComponent
NavigationCancelBottom --|> ReactNativeComponent
NavigationCancelButton --|> ReactNativeComponent
BottomDrawer --|> ReactNativeComponent
SearchPanel --|> ReactNativeComponent
FloatingActionButton --|> ReactNativeComponent
CampusSwitcher --|> ReactNativeComponent
DirectionPath --|> ReactNativeComponent
BuildingPopup --|> ReactNativeComponent
UpcomingEventButton --|> ReactNativeComponent
EventDetailsPopup --|> ReactNativeComponent
NavigationTransportCard --|> ReactNativeComponent
NavigationPathRow --|> ReactNativeComponent

%% ===================== Composition (index files compose RN nodes) =====================
RootLayout *-- HomePageIndex
RootLayout *-- IndoorNavigationIndex
RootLayout *-- ShuttleInfoIndex
RootLayout *-- SettingsIndex

HomePageIndex *-- SearchBar
HomePageIndex *-- SearchPanel
HomePageIndex *-- FloatingActionButton
HomePageIndex *-- CampusSwitcher
HomePageIndex *-- DirectionPath
HomePageIndex *-- NavigationConfigView
HomePageIndex *-- NavigationDirectionHUDBottom
HomePageIndex *-- NavigationInfoBottom
HomePageIndex *-- NavigationCancelBottom
HomePageIndex *-- BuildingPopup
HomePageIndex *-- UpcomingEventButton
HomePageIndex *-- EventDetailsPopup

SearchBar *-- NavigationBar
NavigationBar *-- NavigationInfoTopCombined

NavigationConfigView *-- BottomDrawer
NavigationConfigView *-- NavigationTransportCard
NavigationConfigView *-- NavigationPathRow

NavigationDirectionHUDBottom *-- BottomDrawer
NavigationInfoBottom *-- BottomDrawer

NavigationCancelBottom *-- NavigationCancelButton

%% ===================== Hook usage dependencies =====================
HomePageIndex ..> UseNavigationStateStore
HomePageIndex ..> UseNavigationConfigStore
HomePageIndex ..> UseNavigationInfoStore
NavigationConfigView ..> UseNavigationConfigStore
NavigationConfigView ..> UseNavigationInfoStore
NavigationInfoTopCombined ..> UseNavigationInfoStore
NavigationInfoBottom ..> UseNavigationInfoStore
```