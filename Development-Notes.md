This page chronicles miscellaneous, ongoing issues with development.

The major, ongoing issues will be listed under this page.

# Problems Binding C++ Objects to Lua

On 14 Jun, a design flaw was exposed that revealed binding non-static C++ member functions to Lua is _extraordinarily_ complicated, and is a hard-blocking issue that will delay progress for a significant period of time (up to one week). This problem occurs because we can't just call a function and have access to the object's "this" value (for example, getting the current Lot's objects).

## Candidate Solutions

* Custom bindings. I would prefer these because other binding libraries do not fit the engine design (often binding every function in an object at once or otherwise requiring we change the engine design). However, just figuring out what needs to be done can take a prohibitive period of time; it is VERY complicated. **Don't use templates.**
* Luabind. This uses Boost, which is cancer.
* SWIG. GPL, cancer.
* toLua++. Last updated 2003.

Options aren't very good here so the original goal of passing in the "lot" object to each Lua script may be delayed to BlueBear ET2, and a major part of ET2 (or even ET2 itself) will be setting up the C++ member function bindings.

