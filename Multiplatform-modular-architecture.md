Relates to issue CMMS-Esmorga/Esmorga-Project#24

# Main aspects

1. There are vertical and horizontal modules:
    - Vertical modules contain a complete piece of functionality.
    - Horizontal modules contain common components per layer: UI, domain, infrastructure/data.
1. Vertical and horizontal modules comply with clean architecture.
1. There are also foundation modules and composite modules:
    - Foundation modules include cross-cutting concerns that can potentially be used by any other modules (like SDK libraries).
    - Composite modules include multiple vertical modules (and potentially any other module) and coordinates interactions among them (example home screen module that contains 3 sub-screens each of which is a functional module).
1. Each module can be written in any multiplatform technology (provided it can be imported in a native app).
    - Native modules must be available for the two main platforms (Android and iOS).
    - A multiplatform module can be provided in multiple platforms, but it is preferred to maintain it in a single one (except for totally native ones that must already provide 2 implementations).
1. Vertical modules are independent among each other.
    - Vertical modules can depend on horizontal modules and foundation modules, but not on composite modules or other functional modules.    
    - Horizontal modules must not depend on vertical modules nor composite modules.
    - Composite modules can depend in any module.
    - Foundation modules can only depend on other foundation modules or SDK modules.
1. By default, if no other specific requirements, for a single app:
    - All modules reside in a monorepo whenever possible.
    - All modules are versioned/released together.
1. Available platforms for modules:
    - Android native modules: Kotlin/Gradle preferred.
    - iOS native modules: Swift/SPM preferred.
    - Kotlin MultiPlatform (KMP): Kotlin/Gradle preferred.
    - Flutter.
    - React Native (to be considered).
1. Kotlin MultiPlatform (KMP) modules are packaged in an umbrella KMP module.
    - Flutter modules are packaged in an umbrella Flutter app.
1. DI (Dependency Injection) components in each module can depend on any other componet in the module (in order to instantiate/inject it).


# Component diagram

See source at https://raw.githubusercontent.com/wiki/CMMS-Esmorga/Esmorga-Project/Multiplatform-modular-architecture.plantuml

![architecture proposal component diagram](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/wiki/CMMS-Esmorga/Esmorga-Project/Multiplatform-modular-architecture.plantuml)
