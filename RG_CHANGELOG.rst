RG Changelog
############

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_,
and this project adheres to customized Semantic Versioning e.g.: `verawood-rg.1`

[Unreleased]
************

Fixed:
======
* Course tabs that do not fit the row collapse into the "More..." menu again on narrow screens (VERA-98)

[release/verawood-rg.1] - 2026-12-08
************************************

Fixed:
======
* Courseware no longer renders a sequence or unit of another course pasted into a course URL; it redirects within the course instead (TEA-290)
* Position the grade bar tooltips on the Progress page correctly on the first render (VERA-74)
* Keep the courseware search dialog within the viewport (CC-197)

Added:
======
* Apply branding custom fonts loading for updates block in course outline (TEA-289)
* Mirror the active dark theme inside the course-outline welcome/handouts iframe via the shared ``theme-variant`` cookie (ENG-63)

Removed:
========
* codecov CI action, and the ``coverage`` job left with nothing to do — the fork has no codecov project, so the step failed every run (VERA-6)
