# Controllers

LensStageController queues goTo before attachment and controls one group.
It is a plain handle with no dispose method. LensBudController extends
ChangeNotifier: dispose an externally created instance in State.dispose.
Widgets create/dispose their own internal handles when none are supplied.
LiquidGlassMorphController and LiquidGlassBudController are advanced
ChangeNotifier handles and must be disposed by their creator. A backdrop
controller and ValueNotifier controls/positions are also creator-owned.
Do not share a stage/bud group controller between mounted groups. Named
lens targets are registered only while mounted; duplicate names throw.
