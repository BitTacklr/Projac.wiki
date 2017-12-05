| Breaking | Description | Reason |
|----|----|----|
| YES | `Projac` package split into `Projac.Sql`, `Projac.SqlClient`, `Projac.SQLite` | Rectifying historical decisions |
| YES | `Projac.Connector` package renamed to `Projac` | Rectifying historical decisions |
| YES | `AnonymousConnectedProjection` became `AnonymousProjection`, `AnonymousConnectedProjectionBuilder` became `AnonymousProjectionBuilder`, `ConnectedProjection` became `Projection`, `ConnectedProjectionHandler` became `ProjectionHandler`, `ConnectedProjectionHandlerEnumerator` became `ProjectionHandlerEnumerator`, `ConnectedProjectionHandlerResolver` became `ProjectionHandlerResolver`, `ConnectedProjector` became `Projector`, `ConnectedProjectionScenario` became `ProjectionScenario`, `ConnectedProjectionTestSpecification` became `ProjectionTestSpecification` | Rectifying historical decisions |
| YES | Support for `net45` dropped in favor of `net452` | `net45` is deprecated according to [Microsoft](https://blogs.msdn.microsoft.com/dotnet/2015/12/09/support-ending-for-the-net-framework-4-4-5-and-4-5-1/) |
| NO | Support for `netstandard2.0` and `net46` | Modernization |