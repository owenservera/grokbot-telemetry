# sandbox_telemetry_parse — 2026-12-15 18:55:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2866104 lines=6286
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2795 |
| `process_role_sample` | 2795 |
| `store_fuse_start` | 686 |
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
| `chromeBrowserPssKb` | {'int': 2795} |
| `chromeGpuPssKb` | {'int': 2795} |
| `chromeOtherPssKb` | {'int': 2795} |
| `chromeProcesses` | {'int': 2795} |
| `chromeProfiles` | {'int': 2795} |
| `chromeRendererMaxPssKb` | {'int': 2795} |
| `chromeRendererPssKb` | {'int': 2795} |
| `chromeRenderers` | {'int': 2795} |
| `chromeTabs` | {'int': 2795} |
| `chromeTabsProbedProfiles` | {'int': 2795} |
| `chromeUtilityPssKb` | {'int': 2795} |
| `desktopPssKb` | {'int': 2795} |
| `hostPssKb` | {'int': 2795} |
| `kind` | {'str': 2795} |
| `memAvailableKb` | {'int': 2795} |
| `memTotalKb` | {'int': 2795} |
| `otherPssKb` | {'int': 2795} |
| `processes` | {'int': 2795} |
| `pssFallbackProcesses` | {'int': 2795} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2795} |
| `boundedLogPssKb` | {'int': 2795} |
| `boxNodeOtherPssKb` | {'int': 2795} |
| `cookiePersistPssKb` | {'int': 2795} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2795} |
| `execDaemonWindowProcesses` | {'int': 2795} |
| `execDaemonWindowPssKb` | {'int': 2795} |
| `kind` | {'str': 2795} |
| `playwrightServerPssKb` | {'int': 2795} |
| `playwrightWorkerPssKb` | {'int': 2795} |
| `sandHostPssKb` | {'int': 2795} |
| `sessionSyncPssKb` | {'int': 2795} |
| `supervisorPssKb` | {'int': 2795} |
| `uaGovernorPssKb` | {'int': 2795} |
| `unrecognizedNodeProcesses` | {'int': 2795} |
| `unrecognizedNodePssKb` | {'int': 2795} |
| `webBotAuthPssKb` | {'int': 2795} |
| `windowRouterPssKb` | {'int': 2795} |
| `xfcePanelPssKb` | {'int': 2795} |
| `xvfbPssKb` | {'int': 2795} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 686} |
| `kind` | {'str': 686} |
| `source` | {'str': 686} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2795 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
