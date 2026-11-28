# AI+ family — settings and modules

Deployed by the `aiplus` set-core project type (the base's `devkit/`).
Source: the developer meeting of 2026-11-24 in the business block (decisions 3, settings over code, and
4, general first), owner order 2026-11-24, verbatim: „anything we develop we should develop it reusable
with different numbers” and „may someone will ask for project summary, but won't need worktime logging,
these modules still have to work”. It applies family rule #403 (defaults per company profile). A
product adds its own detail in its own files; this file sets the family floor.

## Settings

1. **A value one firm may want different is a setting, never a constant.** If two firms of the same
   profile could legitimately differ, it is not a constant in code — it goes through the settings
   registry.
2. **One registry per block.** Every setting is declared in it: module, key, type, allowed values, and
   a default per company profile (egyéni vállalkozó, mikro, kisvállalkozás, középvállalkozás, plus the
   splits the corpus shows, such as the tax or bookkeeping regime). One door writes it, with a preview
   of the effect before it is saved.
3. **A change of a setting never breaks old data.** Store the raw unit the data came in with, check on
   write; a re-read of old rows stays correct after the default or the unit changes.
4. **No customer name in a key or a default.** Keys describe the kind of firm or case, never a
   concrete customer.

## Modules

5. **Every module declares its surface**: its tables, keys, settings, tools, screens and one-way
   dependencies on other modules. The declaration is data, checked, not prose.
6. **A module works with every module it does not depend on switched off.** Off means: its tools are
   not listed, its screens are hidden, its doors refuse with the way out, and its data stays readable
   (principle 7). Nothing crashes and nothing half-works.
7. **A summary across modules sums what the switched-on modules contribute**, and is correct when none
   is switched on (an empty or zero summary, never an error).
8. **Customer work enters the core as a module or a setting**, never as a special case in shared code.

## Every change

A change's design carries a „Settings and modules” section — which settings it adds or turns a
constant into, which module it belongs to, what it declares — and its tests run once with the modules
it does not depend on switched off (rule 6).
