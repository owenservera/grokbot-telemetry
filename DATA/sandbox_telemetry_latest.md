# sandbox_telemetry_parse — 2026-12-22 23:25:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7990158 lines=17339
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7794 |
| `process_role_sample` | 7794 |
| `store_fuse_start` | 1739 |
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
| `chromeBrowserPssKb` | {'int': 7794} |
| `chromeGpuPssKb` | {'int': 7794} |
| `chromeOtherPssKb` | {'int': 7794} |
| `chromeProcesses` | {'int': 7794} |
| `chromeProfiles` | {'int': 7794} |
| `chromeRendererMaxPssKb` | {'int': 7794} |
| `chromeRendererPssKb` | {'int': 7794} |
| `chromeRenderers` | {'int': 7794} |
| `chromeTabs` | {'int': 7794} |
| `chromeTabsProbedProfiles` | {'int': 7794} |
| `chromeUtilityPssKb` | {'int': 7794} |
| `desktopPssKb` | {'int': 7794} |
| `hostPssKb` | {'int': 7794} |
| `kind` | {'str': 7794} |
| `memAvailableKb` | {'int': 7794} |
| `memTotalKb` | {'int': 7794} |
| `otherPssKb` | {'int': 7794} |
| `processes` | {'int': 7794} |
| `pssFallbackProcesses` | {'int': 7794} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7794} |
| `boundedLogPssKb` | {'int': 7794} |
| `boxNodeOtherPssKb` | {'int': 7794} |
| `cookiePersistPssKb` | {'int': 7794} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7794} |
| `execDaemonWindowProcesses` | {'int': 7794} |
| `execDaemonWindowPssKb` | {'int': 7794} |
| `kind` | {'str': 7794} |
| `playwrightServerPssKb` | {'int': 7794} |
| `playwrightWorkerPssKb` | {'int': 7794} |
| `sandHostPssKb` | {'int': 7794} |
| `sessionSyncPssKb` | {'int': 7794} |
| `supervisorPssKb` | {'int': 7794} |
| `uaGovernorPssKb` | {'int': 7794} |
| `unrecognizedNodeProcesses` | {'int': 7794} |
| `unrecognizedNodePssKb` | {'int': 7794} |
| `webBotAuthPssKb` | {'int': 7794} |
| `windowRouterPssKb` | {'int': 7794} |
| `xfcePanelPssKb` | {'int': 7794} |
| `xvfbPssKb` | {'int': 7794} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1739} |
| `kind` | {'str': 1739} |
| `source` | {'str': 1739} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7794 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
