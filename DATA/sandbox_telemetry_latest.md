# sandbox_telemetry_parse — 2026-12-18 02:54:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5373627 lines=11661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5239 |
| `process_role_sample` | 5239 |
| `store_fuse_start` | 1173 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5239} |
| `chromeGpuPssKb` | {'int': 5239} |
| `chromeOtherPssKb` | {'int': 5239} |
| `chromeProcesses` | {'int': 5239} |
| `chromeProfiles` | {'int': 5239} |
| `chromeRendererMaxPssKb` | {'int': 5239} |
| `chromeRendererPssKb` | {'int': 5239} |
| `chromeRenderers` | {'int': 5239} |
| `chromeTabs` | {'int': 5239} |
| `chromeTabsProbedProfiles` | {'int': 5239} |
| `chromeUtilityPssKb` | {'int': 5239} |
| `desktopPssKb` | {'int': 5239} |
| `hostPssKb` | {'int': 5239} |
| `kind` | {'str': 5239} |
| `memAvailableKb` | {'int': 5239} |
| `memTotalKb` | {'int': 5239} |
| `otherPssKb` | {'int': 5239} |
| `processes` | {'int': 5239} |
| `pssFallbackProcesses` | {'int': 5239} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5239} |
| `boundedLogPssKb` | {'int': 5239} |
| `boxNodeOtherPssKb` | {'int': 5239} |
| `cookiePersistPssKb` | {'int': 5239} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5239} |
| `execDaemonWindowProcesses` | {'int': 5239} |
| `execDaemonWindowPssKb` | {'int': 5239} |
| `kind` | {'str': 5239} |
| `playwrightServerPssKb` | {'int': 5239} |
| `playwrightWorkerPssKb` | {'int': 5239} |
| `sandHostPssKb` | {'int': 5239} |
| `sessionSyncPssKb` | {'int': 5239} |
| `supervisorPssKb` | {'int': 5239} |
| `uaGovernorPssKb` | {'int': 5239} |
| `unrecognizedNodeProcesses` | {'int': 5239} |
| `unrecognizedNodePssKb` | {'int': 5239} |
| `webBotAuthPssKb` | {'int': 5239} |
| `windowRouterPssKb` | {'int': 5239} |
| `xfcePanelPssKb` | {'int': 5239} |
| `xvfbPssKb` | {'int': 5239} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1173} |
| `kind` | {'str': 1173} |
| `source` | {'str': 1173} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5239 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
