# sandbox_telemetry_parse — 2026-12-17 01:23:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4225353 lines=9193
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4120 |
| `process_role_sample` | 4120 |
| `store_fuse_start` | 943 |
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
| `chromeBrowserPssKb` | {'int': 4120} |
| `chromeGpuPssKb` | {'int': 4120} |
| `chromeOtherPssKb` | {'int': 4120} |
| `chromeProcesses` | {'int': 4120} |
| `chromeProfiles` | {'int': 4120} |
| `chromeRendererMaxPssKb` | {'int': 4120} |
| `chromeRendererPssKb` | {'int': 4120} |
| `chromeRenderers` | {'int': 4120} |
| `chromeTabs` | {'int': 4120} |
| `chromeTabsProbedProfiles` | {'int': 4120} |
| `chromeUtilityPssKb` | {'int': 4120} |
| `desktopPssKb` | {'int': 4120} |
| `hostPssKb` | {'int': 4120} |
| `kind` | {'str': 4120} |
| `memAvailableKb` | {'int': 4120} |
| `memTotalKb` | {'int': 4120} |
| `otherPssKb` | {'int': 4120} |
| `processes` | {'int': 4120} |
| `pssFallbackProcesses` | {'int': 4120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4120} |
| `boundedLogPssKb` | {'int': 4120} |
| `boxNodeOtherPssKb` | {'int': 4120} |
| `cookiePersistPssKb` | {'int': 4120} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4120} |
| `execDaemonWindowProcesses` | {'int': 4120} |
| `execDaemonWindowPssKb` | {'int': 4120} |
| `kind` | {'str': 4120} |
| `playwrightServerPssKb` | {'int': 4120} |
| `playwrightWorkerPssKb` | {'int': 4120} |
| `sandHostPssKb` | {'int': 4120} |
| `sessionSyncPssKb` | {'int': 4120} |
| `supervisorPssKb` | {'int': 4120} |
| `uaGovernorPssKb` | {'int': 4120} |
| `unrecognizedNodeProcesses` | {'int': 4120} |
| `unrecognizedNodePssKb` | {'int': 4120} |
| `webBotAuthPssKb` | {'int': 4120} |
| `windowRouterPssKb` | {'int': 4120} |
| `xfcePanelPssKb` | {'int': 4120} |
| `xvfbPssKb` | {'int': 4120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 943} |
| `kind` | {'str': 943} |
| `source` | {'str': 943} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
