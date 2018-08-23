# Overview

While there are some general accounting features already in webERP, we will need to augment these to facilitate the following functions:
* Enumeration and calculation of overhead rates to be used in COGS calculations.
* Analysis of costing for work orders (open and closed) for use in rolling costs (standard & actual)

# Functional Requirements

This module will enable the following:

* creation of overhead rates
* * designation of applicable cost pools
* * designation of how the rate fits in the hierarchy of cost build up
* * rate approval process (proposed, approved, rejected)
* * rate history
* * control over what the rate is applied to
* Standard/Actual Costing based on closed work orders
* Regular periodic cost rolls (probably coinciding with fiscal year end) for all parts/services
* Ability to run an ad hoc cost roll for a specific part number if needed