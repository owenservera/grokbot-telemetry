# sandbox_telemetry_parse — 2026-12-22 18:42:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7806546 lines=16935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7616 |
| `process_role_sample` | 7616 |
| `store_fuse_start` | 1691 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7616} |
| `chromeGpuPssKb` | {'int': 7616} |
| `chromeOtherPssKb` | {'int': 7616} |
| `chromeProcesses` | {'int': 7616} |
| `chromeProfiles` | {'int': 7616} |
| `chromeRendererMaxPssKb` | {'int': 7616} |
| `chromeRendererPssKb` | {'int': 7616} |
| `chromeRenderers` | {'int': 7616} |
| `chromeTabs` | {'int': 7616} |
| `chromeTabsProbedProfiles` | {'int': 7616} |
| `chromeUtilityPssKb` | {'int': 7616} |
| `desktopPssKb` | {'int': 7616} |
| `hostPssKb` | {'int': 7616} |
| `kind` | {'str': 7616} |
| `memAvailableKb` | {'int': 7616} |
| `memTotalKb` | {'int': 7616} |
| `otherPssKb` | {'int': 7616} |
| `processes` | {'int': 7616} |
| `pssFallbackProcesses` | {'int': 7616} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7616} |
| `boundedLogPssKb` | {'int': 7616} |
| `boxNodeOtherPssKb` | {'int': 7616} |
| `cookiePersistPssKb` | {'int': 7616} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7616} |
| `execDaemonWindowProcesses` | {'int': 7616} |
| `execDaemonWindowPssKb` | {'int': 7616} |
| `kind` | {'str': 7616} |
| `playwrightServerPssKb` | {'int': 7616} |
| `playwrightWorkerPssKb` | {'int': 7616} |
| `sandHostPssKb` | {'int': 7616} |
| `sessionSyncPssKb` | {'int': 7616} |
| `supervisorPssKb` | {'int': 7616} |
| `uaGovernorPssKb` | {'int': 7616} |
| `unrecognizedNodeProcesses` | {'int': 7616} |
| `unrecognizedNodePssKb` | {'int': 7616} |
| `webBotAuthPssKb` | {'int': 7616} |
| `windowRouterPssKb` | {'int': 7616} |
| `xfcePanelPssKb` | {'int': 7616} |
| `xvfbPssKb` | {'int': 7616} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1691} |
| `kind` | {'str': 1691} |
| `source` | {'str': 1691} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7616 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
