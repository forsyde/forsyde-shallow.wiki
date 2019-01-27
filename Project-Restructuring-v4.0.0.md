Here are the main proposals for restructuring the `forsyde-shallow` project and the satellite projects for the next major release (4.0.0). The new structure is partially inspired from the [Haddock](https://github.com/haskell/haddock) project.

At this point the current implementation of `forsyde-shallow` should be split into two packages `forsyde-shallow`, `forsyde-shallow-library` and `forsyde-shallow-utils`. For ease of maintenance and development, all packages, along with `forsyde-shallow-examples` should be located under the _same repository_ at https://github.com/forsyde/forsyde-shallow (however, they are different _possible_ HackageDB packages).

## `forsyde-shallow`

Gathers all the other packages, contains all the build scripts, overarching test suites, CI & automation scripts, package documentation and whatnot. Similar to the [`haddock`](https://hackage.haskell.org/package/haddock) package, it does not export any module itself, but rather glues together other sub-packages. It shall follow the versioning number from the current [`forsyde-shallow`](https://hackage.haskell.org/package/forsyde-shallow) project.

## `forsyde-shallow-library`

Contains a (reduced) core library of the ForSyDe-Shallow project, i.e. all the modules that will be exported by `ForSyDe.Shallow`, along with relevant test suites. It may follow a new versioning. As it is part of a mature project, I propose starting from `1.0.0.0` rather than `0.1.0.0`.

### Modules

* `ForSyDe.Shallow.Core`, (alternatively `ForSyDe.Shallow.Types`), represent the core types described by the ForSyDe methodology. That means `Signal`, `AbstExt` and `Vector`, and as of now that's it! The rest are merely container utilities used for convenience and inherit properties from these three.

* `ForSyDe.Shallow.MoC`, contains the MoC libraries currently implemented. A large audit needs to be performed on each and every module it currently holds:

   - [ ] `Adaptivity`: Decide whether to keep it as part of the `MoC` library or move it to `forsyde-shallow-utils`.
   - [ ] `CSDF`: Update documentation. Decide whether an own MoC or as a sub-module of `SDF` sharing utilities and the `delay` process, which is identical.
   - [ ] `CT`: Needs _major_ cleaning and documentation. According to my Atom research, it is not fully correct.
   - [ ] `DF`, formerly `Dataflow`: Needs to be validated. I need to read the paper and test this library. Discussion on usage is necessary.
   - [ ] `Interface` merging `DomainInterface` and `MoCInterface`: Needs cleaning and testing.
   - [ ] `SADF`: same as `CSDF`.
   - [ ] `SDF`: documentation and maybe restructuring.
   - [ ] `SY`, formerly `Synchronous`: drop `Synchronous.Process` and `Synchronous.Stochastic` which will be migrated to `forsyde-shallow-utils`.
   - [ ] `UT`, formerly `Untimed`: I am not sure whether it has been validated.Usage needs to be discussed. Nevertheless, it still needs some testing.
   - [ ] `DT`?: is a simplified version of `CT`, i.e. carrying values instead of functions, required? If so, implementing it should not be that difficult.


_(TODO: finish wiki page)_

## `forsyde-shallow-utils`

## `forsyde-shallow-examples`