```delphi
  TAQ = class sealed (TAQBase)
  // Private section for local types and constants
  private
    type
    // Enumeration for all public TAQ methods, which returns a TAQ instance
    TAQMethod = (
      // Each related
      aqmEach,
      aqmEachAnimation,
      aqmEachDelay,
      aqmEachInterval,
      aqmEachRepeat,
      aqmEachTimer,

      // Append related
      aqmAppend,
      aqmAppendAQ,
      aqmChildrenAppend,
      aqmParentsAppend,

      // Finish related
      aqmFinishAnimations,
      aqmFinishTimers,

      // Cancel related
      aqmCancelAnimations,
      aqmCancelDelays,
      aqmCancelIntervals,
      aqmCancelTimers,

      // Chain related
      aqmNewChain,
      aqmExcludeChain,
      aqmFilterChain,
      aqmChildrenChain,
      aqmIntervalActorsChain,
      aqmAnimationActorsChain,
      aqmDelayActorsChain,
      aqmDemultiplexChain,
      aqmTimerActorsChain,
      aqmMultiplexChain,
      aqmParentsChain,
      aqmSliceChain,
      aqmEndChain,

      // Conditional chain related
      aqmIfThen,
      aqmIfAll,
      aqmIfAny,
      aqmIfContainsAll,
      aqmIfContainsAny,
      aqmIfContains,
      aqmIfElse,
      aqmIfEnd,

      // Misc
      aqmDebugMessage,
      aqmDie);

    TAQMethods = set of TAQMethod;

    const
    AQEachMethods: TAQMethods = [aqmEach, aqmEachAnimation, aqmEachDelay,
                                 aqmEachInterval, aqmEachRepeat, aqmEachTimer];

    AQAppendMethods: TAQMethods = [aqmAppend, aqmAppendAQ,
                                   aqmChildrenAppend, aqmParentsAppend];

    AQFinishMethods: TAQMethods = [aqmFinishAnimations, aqmFinishTimers];

    AQCancelMethods: TAQMethods = [aqmCancelAnimations, aqmCancelDelays,
                                   aqmCancelIntervals, aqmCancelTimers];

    AQChainMethods: TAQMethods = [aqmNewChain, aqmExcludeChain, aqmFilterChain,
                                  aqmChildrenChain, aqmIntervalActorsChain,
                                  aqmAnimationActorsChain, aqmDelayActorsChain,
                                  aqmDemultiplexChain, aqmTimerActorsChain,
                                  aqmMultiplexChain, aqmParentsChain,
                                  aqmSliceChain, aqmEndChain];

    AQConditionMethods: TAQMethods = [aqmIfThen, aqmIfAll, aqmIfAny,
                                      aqmIfContainsAll, aqmIfContainsAny,
                                      aqmIfContains, aqmIfElse, aqmIfEnd];
  // Private class related stuff
  private
    class var
    FGC: TAQ;
{$IFDEF UseThreadTimer}
    FTimerThread: TTimerThread;
{$ELSE}
    FTimerHandler: Cardinal;
{$ENDIF}
    FActiveIntervalAQs: TAQ;
    FStopWatch: TStopWatch;
    FTick: Int64;
    FComponentsNotifier: TComponentList;
    FIDGenerator: Integer;

    class procedure Initialize;
    class procedure Finalize;

    class function GarbageCollector: TAQ;
    class procedure GlobalIntervalTimerEvent;
    class procedure ComponentsNotification(AComponent: TComponent; Operation: TOperation);
    class function EaseIntegrated(EaseType: TEaseType): TEaseFunction;

    class property Tick: Int64 read FTick;

  // Private instance related stuff
  private
    FLifeTick: Int64;
    FIntervals: TObjectList;
    FCurrentInterval: TInterval;
    FChainedTo: TAQ;
    FConditionCount: Byte;
    FBools: Byte;

    function HasActors(ActorRole: TActorRole; ID: Integer = 0): Boolean;

    procedure LocalIntervalTimerEvent;

    function GetIntervals: TObjectList;
    procedure ClearIntervals;
    procedure AddInterval(Interval: TInterval);
    procedure ProcessInterval(Interval: TInterval);
    procedure RemoveInterval(Interval: TInterval);

    function CustomFiller(Filler: TEachFunction; Append, Recurse: Boolean): TAQ;
    procedure CustomCancel(ActorRole: TActorRole; ID: Integer; Finish: Boolean);
    function CustomActors(ActorRole: TActorRole; ID: Integer; IncludeOrphans: Boolean): TAQ;

    function IfContainsEach(ByClass: TClass): TEachFunction; overload;
    function IfContainsEach(const Objects: TObjectArray): TEachFunction; overload;
    function IfContainsEach(Objects: TObjectList): TEachFunction; overload;
    function IfContainsEach(AQ: TAQ): TEachFunction; overload;

    function ChildrenFiller(AQ: TAQ; O: TObject): Boolean;
    function ParentsFiller(AQ: TAQ; O: TObject): Boolean;

    function IsAlive: Boolean;
    procedure HeartBeat;

    function SupervisorLock(out AQ: TAQ; Method: TAQMethod): Boolean;

    procedure SetRecurse(Value: Boolean);
    function GetRecurse: Boolean;
    procedure SetConditionLock(Value: Boolean);
    function GetConditionLock: Boolean;
    procedure SetImmortally(Value: Boolean);
    function GetImmortally: Boolean;

    property Recurse: Boolean read GetRecurse write SetRecurse;
    property ConditionLock: Boolean read GetConditionLock write SetConditionLock;
    property Immortally: Boolean read GetImmortally write SetImmortally;

  // Because TAQ is sealed, no new methods are introduced as protected, but some must be overriden
  protected
    procedure Notify(Ptr: Pointer; Action: TListNotification); override;

  // Public class related stuff
  public
    class function Managed: TAQ;
    class function Unmanaged: TAQ;

    class function Take(AObject: TObject): TAQ; overload;
    class function Take(const Objects: TObjectArray): TAQ; overload;
    class function Take(Objects: TObjectList): TAQ; overload;
    class function Take<T: class>(Objects: TObjectList<T>): TAQ; overload;

    class function HasActiveActors(CheckActors: TActorRoles; AObject: TObject; ID: Integer = 0): Boolean;

    class function GetUniqueID: Integer;

    class function Ease(EaseType: TEaseType;
      EaseModifier: TEaseModifier = emIn): TEaseFunction; overload;
    class function Ease(const EaseTypes: array of TEaseType;
      EaseModifier: TEaseModifier = emIn): TEaseFunction; overload;
    class function Ease(EaseFunction: TEaseFunction = nil;
      EaseModifier: TEaseModifier = emIn): TEaseFunction; overload;

    class function EaseReal(StartValue, EndValue, Progress: Real; EaseType: TEaseType;
      EaseModifier: TEaseModifier = emIn): Real; overload;
    class function EaseReal(StartValue, EndValue, Progress: Real;
      EaseFunction: TEaseFunction): Real; overload;

    class function EaseInteger(StartValue, EndValue: Integer; Progress: Real; EaseType: TEaseType;
      EaseModifier: TEaseModifier = emIn): Integer; overload;
    class function EaseInteger(StartValue, EndValue: Integer; Progress: Real;
      EaseFunction: TEaseFunction): Integer; overload;

    class function EaseColor(
      StartColor, EndColor: {$IFDEF FMX}TAlphaColor{$ELSE}TColor{$ENDIF}; Progress: Real; EaseType: TEaseType;
      EaseModifier: TEaseModifier = emIn): {$IFDEF FMX}TAlphaColor{$ELSE}TColor{$ENDIF}; overload;
    class function EaseColor(
      StartColor, EndColor: {$IFDEF FMX}TAlphaColor{$ELSE}TColor{$ENDIF}; Progress: Real;
      EaseFunction: TEaseFunction): {$IFDEF FMX}TAlphaColor{$ELSE}TColor{$ENDIF}; overload;

    class function EasePoint(StartPoint, EndPoint: TPoint; Progress: Real; EaseType: TEaseType;
      EaseModifier: TEaseModifier = emIn): TPoint; overload;
    class function EasePoint(StartPoint, EndPoint: TPoint; Progress: Real;
      EaseFunction: TEaseFunction): TPoint; overload;

    class function EaseRect(StartRect, EndRect: TRect; Progress: Real; EaseType: TEaseType;
      EaseModifier: TEaseModifier = emIn): TRect; overload;
    class function EaseRect(StartRect, EndRect: TRect; Progress: Real;
      EaseFunction: TEaseFunction): TRect; overload;

    class function EaseString(const StartString, EndString: String; Progress: Real; EaseType: TEaseType;
      EaseModifier: TEaseModifier = emIn): String; overload;
    class function EaseString(const StartString, EndString: String; Progress: Real;
      EaseFunction: TEaseFunction): String; overload;

  // Public instance related stuff
  public
    constructor Create; override;
    destructor Destroy; override;

    function Each(EachFunction: TEachFunction): TAQ; override;
    function EachInterval(Interval: Integer; Each: TEachFunction; ID: Integer = 0): TAQ;
    function EachTimer(Duration: Integer; Each: TEachFunction; LastEach: TEachFunction = nil;
      ID: Integer = 0): TAQ;
    function EachAnimation(Duration: Integer; Each: TEachFunction; LastEach: TEachFunction = nil;
      ID: Integer = 0): TAQ;
    function EachDelay(Delay: Integer; Each: TEachFunction; ID: Integer = 0): TAQ;
    function EachRepeat(Times: Integer; EachFunction: TEachFunction): TAQ;

    function NewChain: TAQ;
    function EndChain: TAQ;

    function Die: TAQ;

    function Append(AObject: TObject): TAQ; overload;
    function Append(const Objects: TObjectArray): TAQ; overload;
    function Append(Objects: TObjectList): TAQ; overload;
    function AppendAQ(AQ: TAQ): TAQ;

    function ChildrenAppend(Recurse: Boolean = False; ChildrenFiller: TEachFunction = nil): TAQ;
    function ChildrenChain(Recurse: Boolean = False; ChildrenFiller: TEachFunction = nil): TAQ;
    function ParentsAppend(Recurse: Boolean = False; ParentsFiller: TEachFunction = nil): TAQ;
    function ParentsChain(Recurse: Boolean = False; ParentsFiller: TEachFunction = nil): TAQ;

    function MultiplexChain: TAQ;
    function DemultiplexChain: TAQ;

    function AnimationActorsChain(ID: Integer = 0; IncludeOrphans: Boolean = False): TAQ;
    function IntervalActorsChain(ID: Integer = 0; IncludeOrphans: Boolean = False): TAQ;
    function TimerActorsChain(ID: Integer = 0; IncludeOrphans: Boolean = False): TAQ;
    function DelayActorsChain(ID: Integer = 0; IncludeOrphans: Boolean = False): TAQ;

    function FinishAnimations(ID: Integer = 0): TAQ;
    function CancelAnimations(ID: Integer = 0): TAQ;
    function FinishTimers(ID: Integer = 0): TAQ;
    function CancelTimers(ID: Integer = 0): TAQ;
    function CancelDelays(ID: Integer = 0): TAQ;
    function CancelIntervals(ID: Integer = 0): TAQ;

    function FilterChain(ByClass: TClass): TAQ; overload;
    function FilterChain(FilterEach: TEachFunction): TAQ; overload;

    function ExcludeChain(ByClass: TClass): TAQ; overload;
    function ExcludeChain(AObject: TObject): TAQ; overload;
    function ExcludeChain(const Objects: TObjectArray): TAQ; overload;
    function ExcludeChain(Objects: TObjectList): TAQ; overload;
    function ExcludeChain(AQ: TAQ): TAQ; overload;
    function ExcludeChain(ExcludeEach: TEachFunction): TAQ; overload;

    function IfThen(Condition: Boolean): TAQ;
    function IfElse: TAQ;
    function IfEnd: TAQ;

    function IfAll(EachFunction: TEachFunction): TAQ;
    function IfAny(EachFunction: TEachFunction): TAQ;

    function IfContains(AObject: TObject): TAQ;

    function IfContainsAny(ByClass: TClass): TAQ; overload;
    function IfContainsAny(const Objects: TObjectArray): TAQ; overload;
    function IfContainsAny(Objects: TObjectList): TAQ; overload;
    function IfContainsAny(AQ: TAQ): TAQ; overload;

    function IfContainsAll(ByClass: TClass): TAQ; overload;
    function IfContainsAll(const Objects: TObjectArray): TAQ; overload;
    function IfContainsAll(Objects: TObjectList): TAQ; overload;
    function IfContainsAll(AQ: TAQ): TAQ; overload;

    function SliceChain(StartIndex: Integer; Count: Integer = 0): TAQ;

    function DebugMessage(HeadMessage: String = ''; Caption: String = ''): TAQ;

    function Plugin<T: TAQPlugin,CONSTRUCTOR>: T;

    function Contains(AObject: TObject): Boolean;
    procedure Clean;

    property CurrentInterval: TInterval read FCurrentInterval;
  end;
```