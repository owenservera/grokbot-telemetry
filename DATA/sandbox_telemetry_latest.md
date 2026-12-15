# sandbox_telemetry_parse — 2026-12-15 23:24:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3068018 lines=6716
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2992 |
| `process_role_sample` | 2992 |
| `store_fuse_start` | 722 |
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
| `chromeBrowserPssKb` | {'int': 2992} |
| `chromeGpuPssKb` | {'int': 2992} |
| `chromeOtherPssKb` | {'int': 2992} |
| `chromeProcesses` | {'int': 2992} |
| `chromeProfiles` | {'int': 2992} |
| `chromeRendererMaxPssKb` | {'int': 2992} |
| `chromeRendererPssKb` | {'int': 2992} |
| `chromeRenderers` | {'int': 2992} |
| `chromeTabs` | {'int': 2992} |
| `chromeTabsProbedProfiles` | {'int': 2992} |
| `chromeUtilityPssKb` | {'int': 2992} |
| `desktopPssKb` | {'int': 2992} |
| `hostPssKb` | {'int': 2992} |
| `kind` | {'str': 2992} |
| `memAvailableKb` | {'int': 2992} |
| `memTotalKb` | {'int': 2992} |
| `otherPssKb` | {'int': 2992} |
| `processes` | {'int': 2992} |
| `pssFallbackProcesses` | {'int': 2992} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2992} |
| `boundedLogPssKb` | {'int': 2992} |
| `boxNodeOtherPssKb` | {'int': 2992} |
| `cookiePersistPssKb` | {'int': 2992} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2992} |
| `execDaemonWindowProcesses` | {'int': 2992} |
| `execDaemonWindowPssKb` | {'int': 2992} |
| `kind` | {'str': 2992} |
| `playwrightServerPssKb` | {'int': 2992} |
| `playwrightWorkerPssKb` | {'int': 2992} |
| `sandHostPssKb` | {'int': 2992} |
| `sessionSyncPssKb` | {'int': 2992} |
| `supervisorPssKb` | {'int': 2992} |
| `uaGovernorPssKb` | {'int': 2992} |
| `unrecognizedNodeProcesses` | {'int': 2992} |
| `unrecognizedNodePssKb` | {'int': 2992} |
| `webBotAuthPssKb` | {'int': 2992} |
| `windowRouterPssKb` | {'int': 2992} |
| `xfcePanelPssKb` | {'int': 2992} |
| `xvfbPssKb` | {'int': 2992} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 722} |
| `kind` | {'str': 722} |
| `source` | {'str': 722} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2992 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
