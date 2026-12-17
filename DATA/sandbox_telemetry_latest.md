# sandbox_telemetry_parse — 2026-12-17 01:03:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4212923 lines=9165
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4108 |
| `process_role_sample` | 4108 |
| `store_fuse_start` | 939 |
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
| `chromeBrowserPssKb` | {'int': 4108} |
| `chromeGpuPssKb` | {'int': 4108} |
| `chromeOtherPssKb` | {'int': 4108} |
| `chromeProcesses` | {'int': 4108} |
| `chromeProfiles` | {'int': 4108} |
| `chromeRendererMaxPssKb` | {'int': 4108} |
| `chromeRendererPssKb` | {'int': 4108} |
| `chromeRenderers` | {'int': 4108} |
| `chromeTabs` | {'int': 4108} |
| `chromeTabsProbedProfiles` | {'int': 4108} |
| `chromeUtilityPssKb` | {'int': 4108} |
| `desktopPssKb` | {'int': 4108} |
| `hostPssKb` | {'int': 4108} |
| `kind` | {'str': 4108} |
| `memAvailableKb` | {'int': 4108} |
| `memTotalKb` | {'int': 4108} |
| `otherPssKb` | {'int': 4108} |
| `processes` | {'int': 4108} |
| `pssFallbackProcesses` | {'int': 4108} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4108} |
| `boundedLogPssKb` | {'int': 4108} |
| `boxNodeOtherPssKb` | {'int': 4108} |
| `cookiePersistPssKb` | {'int': 4108} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4108} |
| `execDaemonWindowProcesses` | {'int': 4108} |
| `execDaemonWindowPssKb` | {'int': 4108} |
| `kind` | {'str': 4108} |
| `playwrightServerPssKb` | {'int': 4108} |
| `playwrightWorkerPssKb` | {'int': 4108} |
| `sandHostPssKb` | {'int': 4108} |
| `sessionSyncPssKb` | {'int': 4108} |
| `supervisorPssKb` | {'int': 4108} |
| `uaGovernorPssKb` | {'int': 4108} |
| `unrecognizedNodeProcesses` | {'int': 4108} |
| `unrecognizedNodePssKb` | {'int': 4108} |
| `webBotAuthPssKb` | {'int': 4108} |
| `windowRouterPssKb` | {'int': 4108} |
| `xfcePanelPssKb` | {'int': 4108} |
| `xvfbPssKb` | {'int': 4108} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 939} |
| `kind` | {'str': 939} |
| `source` | {'str': 939} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4108 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
