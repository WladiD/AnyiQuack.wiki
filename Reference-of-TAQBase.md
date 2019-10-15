```delphi
  TAQBase = class(TObjectList)
  protected
    function Each(EachFunction: TEachFunction): TAQ; virtual; abstract;
  public
    constructor Create; reintroduce; virtual;
  end;
```