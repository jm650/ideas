# NetControl Mobilization, Demobilization, and Inventory Workflow Specification

**Draft version:** 0.2  
**Status:** Planning / system description  
**Recommended repo path:** `docs/product/mob-demob-inventory-workflow.md`  
**Primary scope:** Incident-level resource check-in, assignment, equipment issue, kit-aware inventory, release coordination, checkout, inventory return, and demob reporting.

---

## 1. Purpose

NetControl shall provide an incident-level mobilization and demobilization workflow that tracks personnel, operational resources, assigned equipment, consumable supplies, release eligibility, demob checkout, and equipment return from portal to portal.

The system shall support the practical ICS principle that a resource that checks into an incident must also be checked out cleanly. In particular, any person, team, apparatus, or resource that receives return-required equipment must have that equipment returned, transferred, damaged, missing, waived, or otherwise exceptioned before final checkout is considered clean.

The workflow shall support simple local drills, CERT/AUXCOMM operations, EOC activations, shelter communications support, field deployments, and larger exercises where Planning, Operations, and Logistics each have distinct responsibilities.

---

## 2. Design stance

This feature shall not be a form-only workflow.

The user-facing workflow should use operational verbs:

```text
Check In
Assign
Issue Gear
Mark Releasable
Start Checkout
Return Gear
Complete Checkout
Close / Confirm Returned Home
```

The ICS mapping shall exist underneath the workflow:

```text
Check In                  -> ICS 211-like accountability
Assignment history         -> Resource status / assignment tracking
Activity documentation     -> ICS 214 support
Equipment issue/return     -> Logistics custody and demob clearance
Demob checkout             -> ICS 221-like release process
Resource/equipment request -> Optional 213RR-like future support
```

The system should teach good incident accountability without making every user operate directly from ICS form numbers.

---

## 3. Core workflow summary

The baseline workflow is:

```text
Expected / requested
Arrived
Checked in
Available
Assigned
Equipped
Active
Marked releasable by Operations
Approved / coordinated for checkout by Planning
Equipment and documentation resolved by Logistics / Documentation
Final checkout completed
Departed
Returned home / closed, if required
```

At minimum, NetControl must track:

1. Who arrived.
2. When they arrived.
3. Where they checked in.
4. What assignment they received.
5. What durable assets were issued to them.
6. What consumables were issued to them.
7. What kit or apparatus they were responsible for.
8. Whether Operations identified them as releasable.
9. Whether Planning coordinated checkout.
10. Whether Logistics recovered or exceptioned return-required items.
11. When the resource checked out.
12. Whether portal-to-portal return was confirmed, when required.

---

## 4. Required core components

The workflow shall be implemented as a group of related components. These are required for the first complete product.

### 4.1 Incident resource component

Tracks people, teams, apparatus, radio caches, stations, and other operational resources participating in an incident.

Examples:

```text
Individual CERT volunteer
AUXCOMM operator
Net Control operator
Planning scribe
Field team
BS245 apparatus
Shelter communications station
Radio cache
```

### 4.2 Check-in component

Provides incident-level check-in records.

Required check-in fields:

```text
incident_id
resource_id
resource_type
display_name
agency_or_organization
checked_in_at
checked_in_location
checked_in_by_user_id
initial_status
contact_method
notes
```

Optional fields:

```text
callsign
phone
email
home_unit
credentials
vehicle
apparatus
expected_assignment
operational_period_id
emergency_contact
```

### 4.3 Assignment component

Tracks operational assignments over time.

A resource may have zero, one, or many assignments during one incident.

Examples:

```text
Tactical Net Control
Command Net Scribe
Field Observer
Damage Assessment Team
BS245 Driver / Operator
Shelter Communications
Logistics Runner
Planning Support
```

Assignments may be linked to:

```text
incident
operational_period
net
location
supervisor
team
apparatus
```

### 4.4 Inventory core component

Tracks durable assets, consumable supplies, kits, and item identifiers.

This is core, not optional, because equipment return drives demob checkout.

Inventory must support:

```text
Durable serialized assets
Durable non-serialized assets
Consumable quantity stock
Kits with durable and consumable components
Apparatus or vehicle-like resources
Multiple item identifiers
Inventory intake
Issue and return transactions
Custody history
Inventory level reporting
```

### 4.5 Equipment issue and return component

Tracks custody of durable assets and issuance of consumables.

Durable assets create custody records and may block checkout.

Consumables create quantity issue/consumption records and do not normally block checkout.

### 4.6 Demob release component

Allows Operations to identify which resources may be released.

Operations may mark a resource as:

```text
not_releasable
release_candidate
hold
release_cancelled
```

Operations does not complete final checkout. Operations identifies what can be released.

### 4.7 Demob coordination component

Allows Planning to coordinate checkout.

Planning may:

```text
review release candidates
create demob checkout packages
set planned release times
assign required checkout stops
track blockers
complete final release
```

### 4.8 Logistics clearance component

Allows Logistics to implement equipment return, kit inspection, restock identification, and missing/damaged item exception handling.

### 4.9 Reporting component

Provides inventory, custody, demob, outstanding return, and resource status reports.

---

## 5. Optional bolt-on components

The system shall be designed so additional capabilities can be enabled later without rewriting the core check-in, inventory, or checkout model.

Bolt-on components should attach to the core workflow through explicit records, not by overloading the base resource or inventory tables.

### 5.1 Resource request bolt-on

Purpose:

Support formal or semi-formal resource and equipment requests.

Possible ICS mapping:

```text
213RR-like request support
resource order number
ordering point / dispatch concurrence
request approval workflow
fulfillment tracking
```

Example:

```text
Request six handheld radios.
Approved by Logistics.
Fulfilled from radio cache.
Assets R-014 through R-019 issued to Field Team 2.
Linked to demob package 221-008.
```

This bolt-on should not be required for MVP.

### 5.2 Barcode / QR scanning bolt-on

Purpose:

Allow Logistics to scan asset tags during issue, return, inspection, and inventory audit.

Core inventory must already support identifiers. This bolt-on adds scanning UI and optional generated labels.

Functions:

```text
generate QR labels
scan asset for issue
scan asset for return
scan kit parent
scan kit component
scan storage bin
audit cache by scan
```

### 5.3 Digital signature bolt-on

Purpose:

Support signatures for issue receipt, equipment return, demob checkout, and exception approval.

Signature events should attach to existing records:

```text
equipment_issue_record
equipment_return_record
demob_checkout_item
demob_package
exception_record
```

### 5.4 Apparatus inspection bolt-on

Purpose:

Support apparatus-specific checkout and return.

Examples:

```text
BS245 apparatus
agency vehicle
communications trailer
generator trailer
```

Possible checks:

```text
keys returned
fuel level recorded
mileage recorded
damage inspection complete
radio installed / operational
equipment compartments checked
vehicle documents returned
```

This should be a bolt-on checklist model, not hard-coded into the basic equipment return table.

### 5.5 Travel and returned-home bolt-on

Purpose:

Support portal-to-portal accountability.

Fields:

```text
departed_incident_at
destination
transportation_method
expected_arrival_at
actual_arrival_confirmed_at
confirmed_by
travel_rest_notes
safety_issue_flag
```

This is important for deployments but should be optional for small local exercises.

### 5.6 Credential and qualification bolt-on

Purpose:

Support credentials, role qualifications, and training status.

Examples:

```text
CERT basic
CERT instructor
AUXCOMM
COML
COMT
ICS-300
ICS-400
PIO
driver qualified
radio programming qualified
```

The core assignment workflow should not require this. It can attach later as a capability check.

### 5.7 Maintenance and repair bolt-on

Purpose:

Support post-incident equipment repair workflow.

Examples:

```text
radio damaged
antenna connector broken
battery will not hold charge
kit case cracked
apparatus issue found
```

This bolt-on may create work orders from damaged equipment return records.

### 5.8 Restock management bolt-on

Purpose:

Create restock tasks and shopping/pull lists for consumables.

Examples:

```text
AA batteries below threshold
ICS 213 forms below load standard
spare fuses consumed
N95 masks below cache minimum
```

The core kit return workflow should identify restock needs. This bolt-on manages fulfillment.

### 5.9 WebEOC / external system integration bolt-on

Purpose:

Export or synchronize incident resource, inventory, and demob data with external emergency management systems.

This should be read-only/export first, not full bidirectional control in MVP.

Possible outputs:

```text
checked-in resources
released resources
outstanding equipment
resource status summary
demob package summary
```

### 5.10 Finance/Admin bolt-on

Purpose:

Support timekeeping, costs, claims, reimbursement, and agency accounting.

Examples:

```text
time records submitted
mileage submitted
receipts submitted
equipment loss cost
apparatus cost
volunteer hours
```

This should not be required for the first mob/demob implementation.

---

## 6. Configuration model

The system shall support enabling or disabling workflow components by tenant, incident, or platform configuration.

Recommended configuration levels:

```text
platform_default
tenant_default
incident_override
```

Examples:

```text
enable_mob_demob_core = true
enable_inventory_core = true
enable_kits = true
enable_consumables = true
enable_apparatus_inspection = false
enable_barcode_scanning = false
enable_resource_requests = false
enable_digital_signatures = false
enable_returned_home_tracking = false
enable_finance_admin = false
```

The first version may hard-enable the core components and leave bolt-on components unimplemented.

---

## 7. Role responsibilities

### 7.1 Operations

Operations identifies which resources may be released.

Operations may:

```text
mark release candidate
place release hold
cancel release candidate
add release reason
set earliest release time
```

Operations should not be responsible for equipment return.

### 7.2 Planning

Planning coordinates the demob process.

Planning may:

```text
review release candidates
create demob packages
assign checkout stops
track demob blockers
approve checkout start
complete final release
produce demob reports
```

Planning owns the demobilization process.

### 7.3 Logistics

Logistics implements equipment issue, return, kit inspection, restock, and missing/damaged item handling.

Logistics may:

```text
create inventory
import inventory
issue durable assets
issue consumables
issue kits
receive returned assets
inspect returned kits
mark equipment missing
mark equipment damaged
create restock tasks
complete equipment clearance
```

Logistics owns physical accountability.

### 7.4 Net Control / Scribe

Net Control and Scribe users may:

```text
check resources in
record assignment notes
view active resources
view assigned equipment
assist with documentation status
```

### 7.5 Incident Commander / Admin

Admin or IC role may:

```text
override blocked checkout
approve exceptions
approve final demob plan
manage configuration
manage inventory types
```

---

## 8. Status models

### 8.1 Resource status

```text
expected
arrived
checked_in
available
assigned
resting
release_candidate
release_approved
checkout_in_progress
checkout_blocked
checked_out
departed
returned_home
closed
```

### 8.2 Durable asset status

```text
available
reserved
issued
transferred
returned_pending_inspection
available_after_inspection
damaged
missing
maintenance
retired
disposed
```

### 8.3 Consumable stock status

```text
available
reserved
loaded_in_kit
issued
consumed
returned_to_stock
expired
disposed
low_stock
out_of_stock
```

### 8.4 Kit status

```text
available
issued
returned_pending_inspection
returned_needs_restock
missing_components
deployment_ready
deployment_ready_with_warnings
not_ready
maintenance
retired
```

### 8.5 Demob package status

```text
draft
release_candidate
approved_for_checkout
checkout_in_progress
blocked
ready_for_final_release
released
closed
cancelled
```

### 8.6 Checkout item status

```text
not_required
pending
complete
waived
exception_missing
exception_damaged
exception_incomplete
blocked
```

---

## 9. Inventory classification

Every inventory type shall have a tracking mode.

Recommended tracking modes:

```text
durable_serialized
durable_nonserialized
consumable_quantity
kit
apparatus
document_packet
```

### 9.1 Durable serialized asset

A physical item with unique identity.

Examples:

```text
Baofeng UV-82HP radio
VHF mobile radio
UHF mobile radio
Laptop
Battery bank
Radio box case
```

Behavior:

```text
can be issued
must usually be returned
has custody history
may block demob checkout
may have serial number
may have asset tag
may have barcode or QR code
may be damaged, missing, maintenance, retired
```

### 9.2 Durable non-serialized asset

Reusable items that may be tracked by quantity or optional asset tag.

Examples:

```text
turn-out coat by size
turn-out pants by size
safety vest
traffic cone
folding table
folding chair
clipboard
```

Behavior:

```text
can be issued by quantity
may require return
may block checkout if return-required
can later be converted to serialized assets
```

### 9.3 Consumable quantity item

Supply items expected to be used up.

Examples:

```text
AA batteries
zip ties
N95 masks
ICS forms
pens
duct tape
gloves
paper
fuses
bottled water
```

Behavior:

```text
issued by quantity
does not normally require return
does not normally block demob
reduces available stock
appears in consumption reports
may trigger restock task
```

### 9.4 Kit

A kit is a managed container with a manifest.

A kit may include:

```text
durable serialized components
durable quantity components
consumable stock components
document packet components
optional components
required components
```

A kit shall not be treated as a single opaque item. It must support component-level issue, return, inspection, restock, and checkout behavior.

---

## 10. Item identification

NetControl shall support multiple identifiers for each durable asset.

A durable asset may have:

```text
NetControl asset tag
manufacturer serial number
agency property number
barcode value
QR code value
RFID value
engraved label
kit label
apparatus number
license plate
MAC address
IMEI
ICCID
temporary operational ID
other identifier
```

Rules:

1. Every durable asset shall have a NetControl internal ID.
2. Every durable asset should have at least one user-visible identifier.
3. Manufacturer serial number is optional.
4. Agency property number is optional.
5. Barcode, QR code, and RFID values are optional.
6. The system shall allow multiple identifiers for one asset.
7. Identifier values should be unique within a tenant for the same identifier type.
8. A user shall be able to search, issue, and return an asset by any identifier.
9. Import validation shall warn or block duplicate identifiers.
10. Kit parent identifiers and component identifiers shall be tracked separately.

Example asset:

```text
Asset: Baofeng UV-82HP
Primary ID: R-014
Serial Number: UV82-0014
Agency Property ID: CERT-RADIO-014
Barcode: 100000014
Status: Issued
Current holder: Field Team 2
```

---

## 11. Kit-aware inventory

### 11.1 Kit template

A kit template defines the standard load for a type of kit.

Example:

```text
Template: Standard VHF Radio Box

Durable return-required components:
- 1 VHF mobile radio
- 1 microphone
- 1 power supply
- 1 antenna
- 1 coax
- 1 case

Consumable load:
- 10 ICS 213 forms
- 10 ICS 214 forms
- 12 AA batteries
- 5 spare fuses
- 6 zip ties
```

### 11.2 Kit instance

A kit instance is an actual kit.

Example:

```text
KIT-VHF-002
Template: Standard VHF Radio Box
Storage: Radio cache shelf 2
Status: deployment_ready
```

### 11.3 Kit manifest

Each kit shall have a manifest.

Manifest fields:

```text
kit_id
component_name
component_tracking_mode
quantity_expected
quantity_loaded
quantity_current
unit_of_measure
required_for_deployment
required_for_return
blocks_checkout_if_missing
consumable
accountability_required
restock_threshold
related_asset_id
related_stock_id
condition_status
notes
```

### 11.4 Durable kit components

Durable components may block checkout.

Example:

```text
KIT-VHF-002
- R-VHF-002, VHF mobile radio, return required
- MIC-002, microphone, return required
- PS-002, power supply, return required
- ANT-002, antenna, return required
- COAX-002, coax, return required
- CASE-002, case, return required
```

### 11.5 Consumable kit components

Consumable components do not normally block checkout.

Example:

```text
KIT-VHF-002
- 10 ICS 213 forms
- 10 ICS 214 forms
- 12 AA batteries
- 5 spare fuses
- 6 zip ties
```

Consumables inside kits should create restock requirements when below threshold.

### 11.6 Kit issue

When a kit is issued, NetControl shall snapshot the manifest at the time of issue.

The snapshot is required because the contents of the kit template may change later.

Issue snapshot shall include:

```text
kit_asset_id
issued_to_resource_id
issued_by_user_id
issued_at
condition_out
return_required_components
consumable_components_loaded
manifest_snapshot_json
notes
```

### 11.7 Kit return

When a kit is returned, Logistics shall perform component-level return inspection.

Durable component return statuses:

```text
returned
damaged
missing
transferred
waived
not_applicable
```

Consumable component return statuses:

```text
remaining_quantity
consumed_quantity
needs_restock
not_checked
```

Example:

```text
KIT-VHF-002 returned by Field Team 2.

Durable components:
- VHF radio: returned, good
- microphone: returned, good
- power supply: returned, good
- antenna: returned, good
- coax: missing
- case: returned, good

Consumables:
- ICS 213 forms: 4 remaining, 6 consumed
- ICS 214 forms: 7 remaining, 3 consumed
- AA batteries: 0 remaining, 12 consumed
- spare fuses: 5 remaining, 0 consumed

Checkout result:
- blocked because coax is missing
- restock required for batteries and ICS 213 forms
```

---

## 12. Inventory intake utility

The inventory utility shall support the following intake methods.

### 12.1 Manual single-item entry

Used for one durable item.

Example:

```text
Item type: Baofeng UV-82HP
Asset tag: R-014
Serial number: UV82-0014
Storage location: Radio Cache
Condition: good
Return required: yes
```

### 12.2 Bulk durable asset creation

Used when adding multiple identifiable assets.

Example:

```text
Create 12 Baofeng UV-82HP radios.
Generate asset tags R-014 through R-025.
Serial numbers optional.
Storage location: Radio Cache.
Return required: yes.
```

### 12.3 Consumable stock entry

Used for quantity stock.

Example:

```text
Item type: AA batteries
Quantity: 144
Unit: each
Storage location: Logistics Bin A
Reorder threshold: 48
Return required: no
```

### 12.4 Kit builder

Used to create kit templates and kit instances.

Steps:

```text
Create parent kit
Select or create kit template
Add durable components
Add consumable components
Set required return rules
Set restock thresholds
Inspect kit
Mark deployment status
```

### 12.5 CSV / spreadsheet import

The import utility shall support validation before commit.

Supported import types:

```text
equipment types
durable assets
consumable stock
kit templates
kit instances
kit components
asset identifiers
```

Import behavior:

```text
upload file
validate rows
show errors and warnings
preview records to be created
commit import
create inventory events
```

---

## 13. Inventory accounting rules

### 13.1 Durable assets

Durable asset issue:

```text
asset status becomes issued
custody record is created
return required by default
checkout may be blocked until resolved
```

Durable asset return:

```text
returned good -> available or returned_pending_inspection
returned damaged -> damaged / maintenance
missing -> missing exception required
transferred -> custody moves to another resource
waived -> exception required
```

### 13.2 Consumables

Consumable issue:

```text
quantity available decreases
issue record is created
return not required by default
demob not blocked by default
consumption appears in reports
```

### 13.3 Consumables inside kits

Preferred model:

```text
Central stock decreases when consumables are loaded into a kit.
Kit tracks quantity loaded.
Kit issue does not reduce central stock again.
Kit return records remaining and consumed quantities.
Restock task is created if below threshold.
```

Simplified MVP model:

```text
Central stock decreases when the kit is issued.
Return inspection estimates consumed quantity.
Restock task is created after return.
```

The preferred model is more accurate for cache management. The simplified model may be acceptable for the first implementation if complexity becomes too high.

---

## 14. Demob checkout rules

1. A resource must be checked in before it can be checked out.
2. Operations may mark a resource as releasable.
3. Planning coordinates the checkout process.
4. Logistics resolves equipment return.
5. Return-required durable assets block clean final checkout until resolved.
6. Consumables do not block checkout by default.
7. Kits block checkout only for unresolved return-required durable components.
8. Consumed kit supplies create restock tasks, not demob blockers.
9. Missing or damaged equipment must create an exception record.
10. Overrides must be audited.
11. A resource marked departed should no longer appear as assigned or available.
12. Multiple resources may be included in one demob package.
13. Each resource inside a demob package must maintain individual checkout status.

---

## 15. Reports

### 15.1 Inventory summary report

Shows inventory posture.

Columns:

```text
item_type
category
tracking_mode
total_owned
available
issued
reserved
missing
damaged
maintenance
storage_location
reorder_threshold
notes
```

Consumable columns:

```text
item_type
quantity_on_hand
quantity_reserved
quantity_available
quantity_loaded_in_kits
quantity_issued_to_incidents
unit_of_measure
reorder_threshold
low_stock
storage_location
```

### 15.2 Low stock report

Shows quantity-tracked items below threshold.

Columns:

```text
item_name
category
storage_location
quantity_on_hand
quantity_available
reorder_threshold
quantity_to_reorder
unit_of_measure
owner_agency
last_restocked_at
```

### 15.3 Deployment readiness report

Shows which durable assets and kits can be deployed.

Statuses:

```text
deployment_ready
deployment_ready_with_warnings
not_ready
missing_components
needs_restock
maintenance
damaged
missing
issued
```

### 15.4 Kit readiness report

Shows whether kits are complete and stocked.

Columns:

```text
kit_id
kit_name
template
status
missing_required_components
consumables_below_threshold
last_inspected_at
last_inspected_by
storage_location
```

### 15.5 Who has what report

Shows all durable assets currently assigned or issued.

Columns:

```text
asset_primary_id
asset_type
asset_description
issued_to_resource
issued_to_person
assignment
incident
net
issued_at
issued_by
expected_return_at
return_required
current_status
contact_info
```

### 15.6 Person/resource equipment report

Shows everything assigned to one person, team, apparatus, or field station.

Example:

```text
Resource: Field Team 2

Durable assets:
- R-014, Baofeng UV-82HP, return required
- KIT-VHF-002, VHF Radio Box, return required
- TC-007, Turn-out coat, return required

Consumables issued:
- 12 AA batteries
- 10 ICS 213 forms
- 4 N95 masks
```

### 15.7 Outstanding return-required equipment report

Shows equipment that must come back before clean demob.

Columns:

```text
asset_id
identifier
asset_type
issued_to
incident
assignment
issued_at
hours_outstanding
demob_status
blocking_checkout
last_contact
notes
```

### 15.8 Missing and damaged asset report

Supports post-incident recovery and repair.

Columns:

```text
asset_id
identifier
asset_type
last_known_holder
incident
assignment
missing_or_damaged_status
reported_by
reported_at
exception_approved_by
followup_required
followup_notes
```

### 15.9 Asset custody history report

Shows lifecycle of one durable asset.

Example:

```text
Asset: R-014, Baofeng UV-82HP

0700 received into Radio Cache
0805 issued to Jason Matthews
1600 returned by Jason Matthews
1610 inspected good
1615 available
```

### 15.10 Incident consumption report

Shows consumables used or distributed during an incident.

Columns:

```text
item_name
quantity_issued
quantity_consumed
quantity_returned_if_applicable
unit_of_measure
issued_to
incident
assignment
notes
```

### 15.11 Demob blocking report

Shows resources that cannot complete checkout.

Columns:

```text
resource
assignment
blocking_reason
asset_or_document
responsible_unit
last_updated
recommended_action
```

---

## 16. Data model sketch

This is a planning-level sketch, not final SQL.

### 16.1 Resource tables

```text
incident_resources
  id
  tenant_id
  incident_id
  person_id nullable
  resource_type
  display_name
  agency_name
  home_unit
  callsign
  phone
  email
  status
  created_at
  updated_at
```

```text
resource_checkins
  id
  tenant_id
  incident_id
  incident_resource_id
  checked_in_at
  checked_in_location
  checked_in_by_user_id
  initial_status
  notes
```

```text
resource_assignments
  id
  tenant_id
  incident_id
  incident_resource_id
  net_id nullable
  operational_period_id nullable
  assignment_type
  assignment_name
  location_text
  started_at
  ended_at nullable
  assigned_by_user_id
  status
  notes
```

### 16.2 Inventory type and asset tables

```text
inventory_item_types
  id
  tenant_id
  name
  category
  description
  default_tracking_mode
  default_requires_return
  default_is_consumable
  default_unit_of_measure
  default_accountability_required
  default_reorder_threshold
  active
  created_at
  updated_at
```

```text
inventory_assets
  id
  tenant_id
  item_type_id
  primary_identifier
  display_name
  owner_agency
  storage_location
  current_status
  condition_status
  requires_return
  is_kit
  notes
  created_at
  updated_at
```

```text
inventory_asset_identifiers
  id
  tenant_id
  asset_id
  identifier_type
  identifier_value
  normalized_identifier_value
  is_primary
  issuing_authority nullable
  notes
  created_at
  updated_at
```

### 16.3 Consumable stock tables

```text
inventory_consumable_stock
  id
  tenant_id
  item_type_id
  storage_location
  quantity_on_hand
  quantity_reserved
  quantity_available
  unit_of_measure
  lot_number nullable
  expiration_date nullable
  owner_agency
  condition_status
  reorder_threshold nullable
  notes
  created_at
  updated_at
```

### 16.4 Kit tables

```text
inventory_kit_templates
  id
  tenant_id
  name
  category
  description
  active
  created_at
  updated_at
```

```text
inventory_kit_template_components
  id
  tenant_id
  kit_template_id
  component_name
  component_category
  component_tracking_mode
  quantity_expected
  unit_of_measure
  required_for_deployment
  required_for_return
  blocks_checkout_if_missing
  consumable
  accountability_required
  restock_threshold nullable
  notes
```

```text
inventory_kits
  id
  tenant_id
  kit_asset_id
  kit_template_id nullable
  kit_name
  deployment_status
  storage_location
  owner_agency
  last_inspected_at nullable
  last_inspected_by_user_id nullable
  notes
```

```text
inventory_kit_components
  id
  tenant_id
  kit_id
  template_component_id nullable
  component_asset_id nullable
  component_stock_id nullable
  component_name
  component_tracking_mode
  quantity_expected
  quantity_loaded
  quantity_current
  unit_of_measure
  required_for_deployment
  required_for_return
  blocks_checkout_if_missing
  consumable
  accountability_required
  restock_threshold nullable
  condition_status
  notes
```

### 16.5 Inventory event and custody tables

```text
inventory_events
  id
  tenant_id
  incident_id nullable
  event_type
  asset_id nullable
  stock_id nullable
  kit_id nullable
  from_resource_id nullable
  to_resource_id nullable
  quantity nullable
  unit_of_measure nullable
  performed_by_user_id
  event_at
  condition_status nullable
  notes
```

```text
inventory_issue_records
  id
  tenant_id
  incident_id
  asset_id nullable
  stock_id nullable
  kit_id nullable
  issued_to_resource_id
  issued_by_user_id
  issued_at
  quantity nullable
  unit_of_measure nullable
  condition_out nullable
  return_required
  expected_return_at nullable
  assignment_id nullable
  status
  notes
```

```text
inventory_return_records
  id
  tenant_id
  issue_record_id
  asset_id nullable
  kit_id nullable
  returned_by_resource_id
  received_by_user_id
  returned_at
  return_status
  condition_in nullable
  exception_id nullable
  notes
```

```text
inventory_kit_issue_records
  id
  tenant_id
  incident_id
  kit_id
  issued_to_resource_id
  issued_by_user_id
  issued_at
  condition_out
  manifest_snapshot_json
  status
  notes
```

```text
inventory_kit_return_records
  id
  tenant_id
  kit_issue_record_id
  received_by_user_id
  returned_at
  condition_in
  return_status
  restock_required
  checkout_blocking
  notes
```

```text
inventory_kit_return_components
  id
  tenant_id
  kit_return_record_id
  component_name
  component_tracking_mode
  component_asset_id nullable
  expected_quantity
  returned_quantity
  consumed_quantity
  missing_quantity
  return_status
  condition_in nullable
  blocks_checkout
  restock_required
  exception_id nullable
  notes
```

### 16.6 Demob tables

```text
demob_packages
  id
  tenant_id
  incident_id
  operational_period_id nullable
  package_number
  status
  planned_release_at nullable
  destination
  transportation_method
  created_by_user_id
  approved_by_user_id nullable
  approved_at nullable
  final_released_by_user_id nullable
  final_released_at nullable
  notes
```

```text
demob_package_resources
  id
  tenant_id
  demob_package_id
  incident_resource_id
  release_status
  ops_release_by_user_id nullable
  ops_release_at nullable
  planning_approved_by_user_id nullable
  planning_approved_at nullable
  final_status
```

```text
demob_checkout_items
  id
  tenant_id
  demob_package_id
  incident_resource_id nullable
  item_type
  item_label
  required
  status
  signoff_role
  signed_off_by_user_id nullable
  signed_off_at nullable
  related_asset_id nullable
  related_kit_id nullable
  related_document_id nullable
  exception_id nullable
  notes
```

```text
demob_exceptions
  id
  tenant_id
  incident_id
  demob_package_id nullable
  incident_resource_id nullable
  asset_id nullable
  kit_id nullable
  exception_type
  reason
  approved_by_user_id nullable
  created_by_user_id
  created_at
  followup_required
  followup_notes
```

---

## 17. API sketch

### 17.1 Resource and check-in APIs

```text
GET    /api/incidents/{incidentId}/resources
POST   /api/incidents/{incidentId}/resources/check-in
GET    /api/incidents/{incidentId}/resources/{resourceId}
PATCH  /api/incidents/{incidentId}/resources/{resourceId}/status
POST   /api/incidents/{incidentId}/resources/{resourceId}/assignments
PATCH  /api/incidents/{incidentId}/assignments/{assignmentId}
```

### 17.2 Inventory APIs

```text
GET    /api/inventory/types
POST   /api/inventory/types

GET    /api/inventory/assets
POST   /api/inventory/assets
GET    /api/inventory/assets/{assetId}
PATCH  /api/inventory/assets/{assetId}

GET    /api/inventory/assets/{assetId}/identifiers
POST   /api/inventory/assets/{assetId}/identifiers
PATCH  /api/inventory/assets/{assetId}/identifiers/{identifierId}
DELETE /api/inventory/assets/{assetId}/identifiers/{identifierId}

GET    /api/inventory/lookup?identifier={identifier}

GET    /api/inventory/consumables
POST   /api/inventory/consumables
PATCH  /api/inventory/consumables/{stockId}

POST   /api/inventory/receive
POST   /api/inventory/adjust
POST   /api/inventory/import/validate
POST   /api/inventory/import/commit
```

### 17.3 Kit APIs

```text
GET    /api/inventory/kit-templates
POST   /api/inventory/kit-templates
GET    /api/inventory/kit-templates/{templateId}

GET    /api/inventory/kits
POST   /api/inventory/kits
GET    /api/inventory/kits/{kitId}
POST   /api/inventory/kits/{kitId}/components
PATCH  /api/inventory/kits/{kitId}/components/{componentId}
POST   /api/inventory/kits/{kitId}/inspect
```

### 17.4 Incident inventory APIs

```text
POST   /api/incidents/{incidentId}/inventory/issue
POST   /api/incidents/{incidentId}/inventory/return
POST   /api/incidents/{incidentId}/inventory/consume

GET    /api/incidents/{incidentId}/inventory/outstanding
GET    /api/incidents/{incidentId}/inventory/consumption-report
GET    /api/incidents/{incidentId}/inventory/missing-damaged-report
GET    /api/incidents/{incidentId}/resources/{resourceId}/inventory
```

### 17.5 Demob APIs

```text
GET    /api/incidents/{incidentId}/demob/release-candidates
POST   /api/incidents/{incidentId}/resources/{resourceId}/mark-release-candidate

POST   /api/incidents/{incidentId}/demob/packages
GET    /api/incidents/{incidentId}/demob/packages/{packageId}
PATCH  /api/incidents/{incidentId}/demob/packages/{packageId}

POST   /api/incidents/{incidentId}/demob/packages/{packageId}/approve-checkout
POST   /api/incidents/{incidentId}/demob/packages/{packageId}/signoff
POST   /api/incidents/{incidentId}/demob/packages/{packageId}/complete
POST   /api/incidents/{incidentId}/demob/packages/{packageId}/exceptions
```

### 17.6 Reports APIs

```text
GET /api/inventory/reports/summary
GET /api/inventory/reports/low-stock
GET /api/inventory/reports/deployment-ready
GET /api/inventory/reports/kit-readiness
GET /api/inventory/reports/who-has-what
GET /api/inventory/reports/missing-damaged
GET /api/inventory/reports/asset-custody-history/{assetId}

GET /api/incidents/{incidentId}/reports/personnel-status
GET /api/incidents/{incidentId}/reports/outstanding-equipment
GET /api/incidents/{incidentId}/reports/demob-status
GET /api/incidents/{incidentId}/reports/consumption
GET /api/incidents/{incidentId}/reports/demob-blocking
```

---

## 18. UI pages

### 18.1 Incident mobilization dashboard

Shows:

```text
Expected resources
Checked-in resources
Available resources
Assigned resources
Resting resources
Release candidates
Checkout in progress
Checkout blocked
Departed
Outstanding equipment
```

### 18.2 Resource detail page

Shows:

```text
identity
check-in information
current assignment
assignment history
currently issued durable assets
issued consumables
issued kits
documentation due
demob status
audit history
```

### 18.3 Inventory home page

Shows:

```text
Durable Assets
Consumables
Kits
Issued Equipment
Low Stock
Missing / Damaged
Import Inventory
Recent Inventory Events
```

### 18.4 Inventory intake wizard

Branches:

```text
Add durable equipment
Add consumable supplies
Create kit template
Create kit instance
Import inventory
Receive stock
Adjust inventory
```

### 18.5 Kit builder page

Shows:

```text
kit parent record
kit template
durable components
consumable components
required return rules
restock thresholds
deployment readiness
inspection history
```

### 18.6 Issue equipment modal

Supports:

```text
search by asset tag
search by serial number
search by agency property number
scan barcode / QR later
issue durable asset
issue kit
issue consumable quantity
show return requirement
```

### 18.7 Demob checkout page

Shows:

```text
resource summary
release approval
required checkout stops
outstanding durable equipment
kit return checklist
documentation due
exceptions
final checkout action
```

---

## 19. Business rules

### 19.1 Resource rules

1. A resource must belong to an incident.
2. A resource may check in without assignment.
3. A resource may have multiple assignments.
4. A resource may not be checked out unless it was checked in.
5. A resource marked departed should not remain active or assigned.

### 19.2 Inventory rules

1. Every durable asset shall be identifiable.
2. A durable asset may have multiple identifiers.
3. A durable asset may be issued only if available, unless overridden.
4. Issuing a durable asset creates a custody record.
5. Return-required durable assets block clean checkout until resolved.
6. Consumables are quantity-based and do not block checkout by default.
7. Consumables may be accountability-required even when not return-required.
8. Inventory changes must create events.
9. Duplicate identifiers must be detected during import and manual entry.

### 19.3 Kit rules

1. Kits are first-class inventory objects.
2. Kits have manifests.
3. Kits may be created from templates.
4. Kits may contain durable and consumable components.
5. Kit issue snapshots the manifest at issue time.
6. Required durable kit components may block checkout.
7. Consumable kit components create restock requirements, not demob blockers.
8. Returned kits must be inspected before becoming deployment-ready again.
9. Kits with missing required durable components are not deployment-ready.
10. Kits below consumable load standard may be not-ready or ready-with-warnings based on configuration.

### 19.4 Demob rules

1. Operations identifies releasable resources.
2. Planning coordinates demob.
3. Logistics resolves physical equipment return.
4. Final checkout is blocked while required items remain pending.
5. Final checkout may proceed only when all required items are complete, waived, or exceptioned.
6. Exceptions must be audited.
7. Overrides must be audited.
8. Multiple resources may share one demob package.
9. Each resource in a demob package maintains individual status.

---

## 20. Acceptance criteria

### 20.1 Check-in

```text
Given an active incident
When a user checks in a resource
Then the resource appears on the incident mobilization dashboard
And the resource has status checked_in or available
And the check-in timestamp is recorded
```

### 20.2 Durable item identification

```text
Given a durable asset
When the asset is created
Then the system requires at least one identifier
And the identifier may be an asset tag, serial number, agency property number, barcode, QR code, or other configured identifier type
```

### 20.3 Multiple identifiers

```text
Given a durable asset has an asset tag and serial number
When a user searches for either value
Then the system returns the same asset
```

### 20.4 Duplicate identifier protection

```text
Given an asset tag already exists
When a user imports another durable asset with the same asset tag
Then the import validation blocks that row
And reports the duplicate identifier
```

### 20.5 Consumable stock creation

```text
Given a user adds 144 AA batteries
When the item is saved as consumable_quantity
Then the system creates a stock record
And issue transactions reduce quantity available
And the item does not require return by default
```

### 20.6 Kit template with consumables

```text
Given a kit template contains both durable and consumable components
When Logistics creates a kit from the template
Then the kit contains return-required durable components
And quantity-based consumable components
And each component has its own return and restock behavior
```

### 20.7 Kit issue snapshot

```text
Given a kit has a manifest
When the kit is issued
Then the issue record stores a manifest snapshot
And later template changes do not alter the historical issue record
```

### 20.8 Kit missing durable component

```text
Given a VHF radio kit was issued
When the kit is returned missing required coax
Then checkout remains blocked
And the missing coax must be returned or exceptioned
```

### 20.9 Kit consumed supplies

```text
Given a kit is returned with all disposable batteries consumed
When Logistics completes kit return inspection
Then demob checkout is not blocked
And a restock task or restock-needed status is created
```

### 20.10 Who has what report

```text
Given durable assets have been issued during an incident
When Logistics opens the Who Has What report
Then the system shows each issued asset
And the person/resource currently responsible for it
And the assignment, incident, issue time, and return requirement
```

### 20.11 Checkout blocked by equipment

```text
Given a checked-in resource has outstanding return-required equipment
When Planning attempts final checkout
Then final checkout is denied
And the API returns the unresolved equipment items
```

### 20.12 Checkout allowed after return

```text
Given all return-required equipment has been returned or exceptioned
And all required documentation items are complete or waived
When Planning completes final checkout
Then the resource status becomes checked_out or departed
And the final checkout timestamp is recorded
```

---

## 21. Suggested implementation slices

### Slice 1: Incident resource check-in

Deliver:

```text
incident_resources table
resource_checkins table
check-in endpoint
check-in UI
incident mobilization dashboard
basic status model
```

### Slice 2: Inventory type and identifier foundation

Deliver:

```text
inventory_item_types
inventory_assets
inventory_asset_identifiers
manual durable asset entry
identifier lookup endpoint
duplicate identifier validation
```

### Slice 3: Consumable stock foundation

Deliver:

```text
inventory_consumable_stock
receive stock
adjust stock
issue consumable quantity
inventory summary report
low stock report
```

### Slice 4: Inventory intake utility

Deliver:

```text
manual entry wizard
bulk durable creation
CSV validation
CSV commit
inventory event creation
```

### Slice 5: Kit templates and kit instances

Deliver:

```text
kit template tables
kit component tables
create kit from template
durable component support
consumable component support
kit readiness status
```

### Slice 6: Equipment issue

Deliver:

```text
issue durable asset
issue consumable quantity
issue kit
show issued gear on resource detail
who-has-what report
```

### Slice 7: Equipment and kit return

Deliver:

```text
return durable asset
return kit with component-level inspection
mark missing/damaged
record consumable remaining/consumed quantities
create restock-needed status
outstanding returns report
```

### Slice 8: Release candidate workflow

Deliver:

```text
Ops marks release candidate
Planning release board
hold / unhold release
earliest release time
release reason
```

### Slice 9: Demob checkout package

Deliver:

```text
create demob package
add one or more resources
generate checkout items from outstanding equipment
generate default documentation and signoff items
```

### Slice 10: Checkout blocking and exceptions

Deliver:

```text
deny final checkout when blockers exist
allow missing/damaged/waived exceptions
audit overrides
complete final checkout
```

### Slice 11: Reports and document generation

Deliver:

```text
ICS 211-style check-in report
ICS 221-style demob checkout report
inventory summary
who-has-what
outstanding returns
missing/damaged
kit readiness
incident consumption
demob blocking
```

### Slice 12: Optional bolt-ons

Deliver later as separate slices:

```text
barcode / QR scanning
digital signatures
resource requests / 213RR-like support
apparatus inspection
returned-home tracking
credential checks
maintenance work orders
restock fulfillment
WebEOC export
Finance/Admin
```

---

## 22. Recommended repository placement

Place this file in:

```text
docs/specifications/mob-demob-inventory-workflow.md
```

If the repo does not already have `docs/specifications`, create it.

Alternative paths, in order of preference:

```text
docs/specifications/mob-demob-inventory-workflow.md
docs/design/mob-demob-inventory-workflow.md
docs/planning/mob-demob-inventory-workflow.md
```

Do not place this directly under `database/`, `app/`, or `web/` yet. This is a cross-cutting product/system specification that will later drive schema, API, frontend, and contract slices.
