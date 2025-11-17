AutoTuner uses SQL Server with EF Core.

## Tables

-   Cars
-   TuningParts
-   CarTuning
-   PerformanceHistories
-   Workshops

## ERD

+-------------------+            +-----------------------+
|       Cars        |            |     TuningParts       |
+-------------------+            +-----------------------+
| Id (PK)           |            | Id (PK)               |
| Brand             |            | Name                  |
| Model             |            | Category              |
| Year              |            | Description           |
| BasePower         |            | PowerGain             |
| BaseTorque        |            | TorqueGain            |
| FuelType          |            | EfficiencyImpact      |
| UserId            |            | Cost                  |
+-------------------+            | RecommendedForStyle   |
                                 +-----------------------+
          |                                  |
          | 1                                | *
          |                                  |
          |                                  |
          |            +---------------------+  
          |            |
          v            v
+---------------------------+
|        CarTuning          |
+---------------------------+
| Id (PK)                   |
| CarId (FK)                |
| TuningPartId (FK)         |
| DateApplied               |
+---------------------------+
          |
          | 1
          |
          v
+---------------------------+
|   PerformanceHistories    |
+---------------------------+
| Id (PK)                   |
| CarId (FK)                |
| OldPower                  |
| NewPower                  |
| OldTorque                 |
| NewTorque                 |
| DateApplied               |
+---------------------------+

+---------------------------+
|        Workshops          |
+---------------------------+
| Id (PK)                   |
| Name                      |
| City                      |
| Address                   |
| Latitude                  |
| Longitude                 |
| Specialization            |
+---------------------------+

