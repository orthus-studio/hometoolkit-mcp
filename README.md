# Home Toolkit MCP Server

A free, public, no-auth remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server providing 20 deterministic, read-only residential engineering calculators, equipment serial-number age decoders (161 brands), appliance fault-code diagnostics (321+ codes), and US home hazard/reference lookups from [Home Toolkit](https://hometoolkit.org).

- **Remote Endpoint (Streamable HTTP):** `https://hometoolkit.org/mcp`
- **Server Card:** `https://hometoolkit.org/.well-known/mcp/server-card.json`
- **Authentication:** None required (free, no API key)
- **Safety:** All 20 tools are strictly read-only (`readOnlyHint: true`, `idempotentHint: true`, `destructiveHint: false`) and output physical engineering units (BTU/hr, tonnage, CFM, GPM, amps, kWh, therms, gallons, cubic yards) and reference tables only.

## Tools (20)

### Equipment Diagnostics & Age Decoders

| Tool | Description |
| --- | --- |
| `decode_equipment_serial` | Decode manufacture year, month/week, age, typical service life, and refrigerant era for HVAC units, water heaters, and home appliances across 161 manufacturer brands (auto-scans matching formats when brand is omitted). |
| `lookup_appliance_error_code` | Look up diagnostic fault codes across 321+ appliance error codes (Whirlpool, Maytag, GE, Samsung, LG, Frigidaire, Electrolux, Bosch, KitchenAid, Amana) with plain-English meaning, severity level, and technician inspection checks. |
| `assess_hvac_or_appliance_repair` | Evaluate repair vs replacement for HVAC equipment or major home appliances from age, failure severity, and repair history, or check standard vs cold-climate vs dual-fuel heat pump climate fit (physical/lifespan assessment only). |

### HVAC Sizing & Indoor Air Quality

| Tool | Description |
| --- | --- |
| `calculate_ac_size` | Estimate residential central air conditioner cooling load in BTU/hr and tonnage from conditioned square footage and IECC climate zone. |
| `calculate_heating_size` | Estimate residential heating load in BTU/hr and nominal heat-pump tonnage from floor area, insulation level, ceiling height, and winter climate. |
| `calculate_mini_split_size` | Estimate ductless mini-split head capacity (BTU/hr) for one room across cooling and winter heating loads, including standard vs cold-climate heat-pump derating. |
| `calculate_seer_efficiency` | Compare annual cooling electricity consumption (kWh) and percent energy reduction between two SEER/SEER2 ratings for a given AC tonnage and IECC climate zone. |
| `calculate_duct_and_grille_size` | Size round or rectangular HVAC ducts (equal-friction Darcy-Weisbach + Huebscher equations) and stock return grilles, filter grilles, or supply registers for quiet residential airflow. |
| `calculate_ventilation_and_dehumidifier` | Size basement/crawlspace dehumidifiers (pints/day), bathroom exhaust fans (CFM), kitchen range hoods (CFM + 400 CFM makeup-air check), or ASHRAE 62.2 whole-house ventilation (CFM and ACH). |

### Plumbing, Water & Septic

| Tool | Description |
| --- | --- |
| `calculate_water_heater_size` | Size tank water heaters (first-hour rating and nominal gallons), tankless units (GPM, temperature rise, BTU/hr), or compare tank vs tankless vs heat-pump water heaters by peak fit and annual energy use (kWh, therms, or gallons of propane). |
| `calculate_septic_size_and_pumping` | Estimate minimum septic tank capacity by bedrooms and state rules (EPA/state tables) and pumping schedule interval by tank size, household size, garbage disposal use, and last pumped year. |
| `calculate_plumbing_pipes_and_pumps` | Run residential plumbing hydraulic calculators: horizontal drain slope, drain/vent pipe sizing (Hunter DFU + Manning), water supply main sizing (Hunter WSFU + Hazen-Williams), well pressure tank drawdown (Boyle's law), sump pump total dynamic head (TDH), or French drain quantities. |
| `calculate_water_softener_size` | Estimate water softener grain capacity class, daily/weekly grain load (with iron compensation and 25% reserve margin), and regeneration cadence from household size and water hardness. |

### Electrical & Backup Power

| Tool | Description |
| --- | --- |
| `calculate_generator_size` | Estimate home backup generator wattage and kW class (portable, large portable, air-cooled standby, or whole-home liquid-cooled) from selected appliances, largest motor starting surge, and 20% headroom. |
| `check_electrical_panel_capacity` | Estimate existing dwelling electrical panel load in amps and percent of panel rating using a simplified NEC 220.83 method, including Level 2 EV chargers, HVAC, strip heat, and major electric appliances. |

### Building Envelope, Hazards & US Location Reference

| Tool | Description |
| --- | --- |
| `calculate_attic_and_exterior` | Run attic insulation R-value & loose-fill bag count, attic ventilation net free area (1/150 vs 1/300), gutter & downspout sizing, roof life expectancy, ENERGY STAR insulation R-value, and ENERGY STAR v7.0 window U-factor/SHGC lookups. |
| `calculate_dumpster_size` | Estimate loose debris volume (cubic yards), approximate load weight (tons), roll-off container class (10, 20, 30, or 40 yard, or heavy-debris box), haul count, and driveway clearance. |
| `check_home_age_and_hazards` | Screen age-related home systems and residential hazard indicators: whole-home age systems & era materials, electrical wiring era, sewer/supply pipe era, foundation crack severity, mold risk, and winter pipe-freeze risk. |
| `lookup_location_home_data` | Look up US homeowner reference tables: EPA county radon zones, subterranean/drywood termite risk zones, residential permit rules by state and job, official state contractor license lookup boards (plumbing/HVAC/electrical), and pest active seasons. |
| `identify_home_pest_or_attic_noise` | Rank likely household pests from visual/physical clues or identify likely animals making noises in an attic with inspection guidance and legal notes. |

## Quick Start

### Claude Desktop / Claude.ai (Custom Connectors)

1. Open **Settings → Connectors** (or **Integrations**).
2. Click **Add custom connector**.
3. Enter:
   - **Name:** `Home Toolkit`
   - **Remote MCP server URL:** `https://hometoolkit.org/mcp`
4. Leave authentication blank and save.

### Claude Code

```bash
claude mcp add --transport http hometoolkit https://hometoolkit.org/mcp
```

### Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "hometoolkit": {
      "url": "https://hometoolkit.org/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "hometoolkit": {
      "type": "http",
      "url": "https://hometoolkit.org/mcp"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "hometoolkit": {
      "serverUrl": "https://hometoolkit.org/mcp"
    }
  }
}
```

### Antigravity

Add to your Antigravity MCP configuration (`mcp_config.json`):

```json
{
  "mcpServers": {
    "hometoolkit": {
      "serverUrl": "https://hometoolkit.org/mcp"
    }
  }
}
```

## Example Prompts

- *"Decode Carrier HVAC serial number `1814E12345` — how old is it and what refrigerant era is it from?"*
- *"My LG washer is showing error code `OE`. What does it mean and what does a technician inspect?"*
- *"Can a 100-amp electrical panel handle a 48A Level 2 EV charger in a 2,000 sq ft home with central AC and an electric range?"*
- *"Check EPA radon zone and residential water-heater permit requirements for Travis County, TX."*

## Links

- **Website & Interactive Tools:** [hometoolkit.org](https://hometoolkit.org)
- **Privacy Policy:** [hometoolkit.org/privacy](https://hometoolkit.org/privacy)
- **Terms of Use:** [hometoolkit.org/terms](https://hometoolkit.org/terms)
- **Contact:** `contact@hometoolkit.org`

## License

MIT — see [LICENSE](./LICENSE).
