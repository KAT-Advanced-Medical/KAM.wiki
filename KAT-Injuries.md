This page will give you a few lines of code to set exact injuries to your patients(These are also available as Zeus Modules). If you want to give someone some KAT Injury or something else, put one of these snippets inside the unit init field or change this to some variable name which will said unit have publicly assigned and execute it:

**For Obstruction:**
```sqf
_this setVariable ["kat_airway_obstruction", true, true];
```

**For Occlusion:**
```sqf
_this setVariable ["KAT_medical_airwayOccluded", true, true];
```

**For Pneumothorax:**
```sqf
[_this, 0.5] call ace_medical_status_fnc_adjustPainLevel;
[_this] call kat_breathing_fnc_handleBreathing;
_this setVariable ["KAT_medical_pneumothorax", true, true];
```

**For Hemopneumothorax:**

```sqf
[_this, 0.7] call ace_medical_status_fnc_adjustPainLevel;
[_this] call kat_breathing_fnc_handleBreathing;
_this setVariable ["KAT_medical_hemopneumothorax", true, true];
```

**For Tension Pneumothorax:**
```sqf
[_this, 0.7] call ace_medical_status_fnc_adjustPainLevel;
[_this] call kat_breathing_fnc_handleBreathing;
_this setVariable ["KAT_medical_tensionpneumothorax", true, true];
```