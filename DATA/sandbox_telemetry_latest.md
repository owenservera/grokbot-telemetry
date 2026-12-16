# sandbox_telemetry_parse — 2026-12-16 05:12:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3308939 lines=7241
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3226 |
| `process_role_sample` | 3226 |
| `store_fuse_start` | 779 |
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
| `chromeBrowserPssKb` | {'int': 3226} |
| `chromeGpuPssKb` | {'int': 3226} |
| `chromeOtherPssKb` | {'int': 3226} |
| `chromeProcesses` | {'int': 3226} |
| `chromeProfiles` | {'int': 3226} |
| `chromeRendererMaxPssKb` | {'int': 3226} |
| `chromeRendererPssKb` | {'int': 3226} |
| `chromeRenderers` | {'int': 3226} |
| `chromeTabs` | {'int': 3226} |
| `chromeTabsProbedProfiles` | {'int': 3226} |
| `chromeUtilityPssKb` | {'int': 3226} |
| `desktopPssKb` | {'int': 3226} |
| `hostPssKb` | {'int': 3226} |
| `kind` | {'str': 3226} |
| `memAvailableKb` | {'int': 3226} |
| `memTotalKb` | {'int': 3226} |
| `otherPssKb` | {'int': 3226} |
| `processes` | {'int': 3226} |
| `pssFallbackProcesses` | {'int': 3226} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3226} |
| `boundedLogPssKb` | {'int': 3226} |
| `boxNodeOtherPssKb` | {'int': 3226} |
| `cookiePersistPssKb` | {'int': 3226} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3226} |
| `execDaemonWindowProcesses` | {'int': 3226} |
| `execDaemonWindowPssKb` | {'int': 3226} |
| `kind` | {'str': 3226} |
| `playwrightServerPssKb` | {'int': 3226} |
| `playwrightWorkerPssKb` | {'int': 3226} |
| `sandHostPssKb` | {'int': 3226} |
| `sessionSyncPssKb` | {'int': 3226} |
| `supervisorPssKb` | {'int': 3226} |
| `uaGovernorPssKb` | {'int': 3226} |
| `unrecognizedNodeProcesses` | {'int': 3226} |
| `unrecognizedNodePssKb` | {'int': 3226} |
| `webBotAuthPssKb` | {'int': 3226} |
| `windowRouterPssKb` | {'int': 3226} |
| `xfcePanelPssKb` | {'int': 3226} |
| `xvfbPssKb` | {'int': 3226} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 779} |
| `kind` | {'str': 779} |
| `source` | {'str': 779} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3226 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
