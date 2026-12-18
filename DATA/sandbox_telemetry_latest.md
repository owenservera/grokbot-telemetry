# sandbox_telemetry_parse — 2026-12-18 23:27:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6247791 lines=13558
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6094 |
| `process_role_sample` | 6094 |
| `store_fuse_start` | 1360 |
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
| `chromeBrowserPssKb` | {'int': 6094} |
| `chromeGpuPssKb` | {'int': 6094} |
| `chromeOtherPssKb` | {'int': 6094} |
| `chromeProcesses` | {'int': 6094} |
| `chromeProfiles` | {'int': 6094} |
| `chromeRendererMaxPssKb` | {'int': 6094} |
| `chromeRendererPssKb` | {'int': 6094} |
| `chromeRenderers` | {'int': 6094} |
| `chromeTabs` | {'int': 6094} |
| `chromeTabsProbedProfiles` | {'int': 6094} |
| `chromeUtilityPssKb` | {'int': 6094} |
| `desktopPssKb` | {'int': 6094} |
| `hostPssKb` | {'int': 6094} |
| `kind` | {'str': 6094} |
| `memAvailableKb` | {'int': 6094} |
| `memTotalKb` | {'int': 6094} |
| `otherPssKb` | {'int': 6094} |
| `processes` | {'int': 6094} |
| `pssFallbackProcesses` | {'int': 6094} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6094} |
| `boundedLogPssKb` | {'int': 6094} |
| `boxNodeOtherPssKb` | {'int': 6094} |
| `cookiePersistPssKb` | {'int': 6094} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6094} |
| `execDaemonWindowProcesses` | {'int': 6094} |
| `execDaemonWindowPssKb` | {'int': 6094} |
| `kind` | {'str': 6094} |
| `playwrightServerPssKb` | {'int': 6094} |
| `playwrightWorkerPssKb` | {'int': 6094} |
| `sandHostPssKb` | {'int': 6094} |
| `sessionSyncPssKb` | {'int': 6094} |
| `supervisorPssKb` | {'int': 6094} |
| `uaGovernorPssKb` | {'int': 6094} |
| `unrecognizedNodeProcesses` | {'int': 6094} |
| `unrecognizedNodePssKb` | {'int': 6094} |
| `webBotAuthPssKb` | {'int': 6094} |
| `windowRouterPssKb` | {'int': 6094} |
| `xfcePanelPssKb` | {'int': 6094} |
| `xvfbPssKb` | {'int': 6094} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1360} |
| `kind` | {'str': 1360} |
| `source` | {'str': 1360} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6094 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
