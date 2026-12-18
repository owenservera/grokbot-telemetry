# sandbox_telemetry_parse — 2026-12-18 17:46:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6003470 lines=13029
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5855 |
| `process_role_sample` | 5855 |
| `store_fuse_start` | 1309 |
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
| `chromeBrowserPssKb` | {'int': 5855} |
| `chromeGpuPssKb` | {'int': 5855} |
| `chromeOtherPssKb` | {'int': 5855} |
| `chromeProcesses` | {'int': 5855} |
| `chromeProfiles` | {'int': 5855} |
| `chromeRendererMaxPssKb` | {'int': 5855} |
| `chromeRendererPssKb` | {'int': 5855} |
| `chromeRenderers` | {'int': 5855} |
| `chromeTabs` | {'int': 5855} |
| `chromeTabsProbedProfiles` | {'int': 5855} |
| `chromeUtilityPssKb` | {'int': 5855} |
| `desktopPssKb` | {'int': 5855} |
| `hostPssKb` | {'int': 5855} |
| `kind` | {'str': 5855} |
| `memAvailableKb` | {'int': 5855} |
| `memTotalKb` | {'int': 5855} |
| `otherPssKb` | {'int': 5855} |
| `processes` | {'int': 5855} |
| `pssFallbackProcesses` | {'int': 5855} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5855} |
| `boundedLogPssKb` | {'int': 5855} |
| `boxNodeOtherPssKb` | {'int': 5855} |
| `cookiePersistPssKb` | {'int': 5855} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5855} |
| `execDaemonWindowProcesses` | {'int': 5855} |
| `execDaemonWindowPssKb` | {'int': 5855} |
| `kind` | {'str': 5855} |
| `playwrightServerPssKb` | {'int': 5855} |
| `playwrightWorkerPssKb` | {'int': 5855} |
| `sandHostPssKb` | {'int': 5855} |
| `sessionSyncPssKb` | {'int': 5855} |
| `supervisorPssKb` | {'int': 5855} |
| `uaGovernorPssKb` | {'int': 5855} |
| `unrecognizedNodeProcesses` | {'int': 5855} |
| `unrecognizedNodePssKb` | {'int': 5855} |
| `webBotAuthPssKb` | {'int': 5855} |
| `windowRouterPssKb` | {'int': 5855} |
| `xfcePanelPssKb` | {'int': 5855} |
| `xvfbPssKb` | {'int': 5855} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1309} |
| `kind` | {'str': 1309} |
| `source` | {'str': 1309} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5855 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
