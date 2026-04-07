events/game/ versus events/caep/
-events/game/ = native domain events
-events/caep/ = standards-shaped security events
-events/mapping/ = how one becomes the other

This is important because CAEP event types are specific and should not be polluted with arbitrary game payloads. CAEP defines a distinct event-type namespace and uses explicit subjects, optional timestamps, reasons, and other claims.