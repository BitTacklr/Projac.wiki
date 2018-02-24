| Breaking | Description | Reason |
|----|----|----|
| YES | `Projac` package split into `Projac.Sql`, `Projac.SqlClient`, `Projac.SQLite` | Fixing historical decisions |
| YES | `Projac.Connector` package renamed to `Projac` | Fixing historical decisions |
| YES | `AnonymousConnectedProjection` became `AnonymousProjection`, `AnonymousConnectedProjectionBuilder` became `AnonymousProjectionBuilder`, `ConnectedProjection` became `Projection`, `ConnectedProjectionHandler` became `ProjectionHandler`, `ConnectedProjectionHandlerEnumerator` became `ProjectionHandlerEnumerator`, `ConnectedProjectionHandlerResolver` became `ProjectionHandlerResolver`, `ConnectedProjector` became `Projector`, `ConnectedProjectionScenario` became `ProjectionScenario`, `ConnectedProjectionTestSpecification` became `ProjectionTestSpecification` | Fixing historical decisions |
| YES | Support for `net45` dropped in favor of `net452` | `net45` is deprecated according to [Microsoft](https://blogs.msdn.microsoft.com/dotnet/2015/12/09/support-ending-for-the-net-framework-4-4-5-and-4-5-1/) |
| NO | Support for `netstandard2.0` and `net46` | Modernization |

Read [here](UpgradeTo0.1.0) how to upgrade from an earlier version.