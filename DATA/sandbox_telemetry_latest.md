# sandbox_telemetry_parse — 2026-12-16 11:16:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3569710 lines=7801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3480 |
| `process_role_sample` | 3480 |
| `store_fuse_start` | 831 |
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
| `chromeBrowserPssKb` | {'int': 3480} |
| `chromeGpuPssKb` | {'int': 3480} |
| `chromeOtherPssKb` | {'int': 3480} |
| `chromeProcesses` | {'int': 3480} |
| `chromeProfiles` | {'int': 3480} |
| `chromeRendererMaxPssKb` | {'int': 3480} |
| `chromeRendererPssKb` | {'int': 3480} |
| `chromeRenderers` | {'int': 3480} |
| `chromeTabs` | {'int': 3480} |
| `chromeTabsProbedProfiles` | {'int': 3480} |
| `chromeUtilityPssKb` | {'int': 3480} |
| `desktopPssKb` | {'int': 3480} |
| `hostPssKb` | {'int': 3480} |
| `kind` | {'str': 3480} |
| `memAvailableKb` | {'int': 3480} |
| `memTotalKb` | {'int': 3480} |
| `otherPssKb` | {'int': 3480} |
| `processes` | {'int': 3480} |
| `pssFallbackProcesses` | {'int': 3480} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3480} |
| `boundedLogPssKb` | {'int': 3480} |
| `boxNodeOtherPssKb` | {'int': 3480} |
| `cookiePersistPssKb` | {'int': 3480} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3480} |
| `execDaemonWindowProcesses` | {'int': 3480} |
| `execDaemonWindowPssKb` | {'int': 3480} |
| `kind` | {'str': 3480} |
| `playwrightServerPssKb` | {'int': 3480} |
| `playwrightWorkerPssKb` | {'int': 3480} |
| `sandHostPssKb` | {'int': 3480} |
| `sessionSyncPssKb` | {'int': 3480} |
| `supervisorPssKb` | {'int': 3480} |
| `uaGovernorPssKb` | {'int': 3480} |
| `unrecognizedNodeProcesses` | {'int': 3480} |
| `unrecognizedNodePssKb` | {'int': 3480} |
| `webBotAuthPssKb` | {'int': 3480} |
| `windowRouterPssKb` | {'int': 3480} |
| `xfcePanelPssKb` | {'int': 3480} |
| `xvfbPssKb` | {'int': 3480} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 831} |
| `kind` | {'str': 831} |
| `source` | {'str': 831} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3480 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
