# sandbox_telemetry_parse — 2026-12-22 15:21:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7668722 lines=16636
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7482 |
| `process_role_sample` | 7482 |
| `store_fuse_start` | 1660 |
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
| `chromeBrowserPssKb` | {'int': 7482} |
| `chromeGpuPssKb` | {'int': 7482} |
| `chromeOtherPssKb` | {'int': 7482} |
| `chromeProcesses` | {'int': 7482} |
| `chromeProfiles` | {'int': 7482} |
| `chromeRendererMaxPssKb` | {'int': 7482} |
| `chromeRendererPssKb` | {'int': 7482} |
| `chromeRenderers` | {'int': 7482} |
| `chromeTabs` | {'int': 7482} |
| `chromeTabsProbedProfiles` | {'int': 7482} |
| `chromeUtilityPssKb` | {'int': 7482} |
| `desktopPssKb` | {'int': 7482} |
| `hostPssKb` | {'int': 7482} |
| `kind` | {'str': 7482} |
| `memAvailableKb` | {'int': 7482} |
| `memTotalKb` | {'int': 7482} |
| `otherPssKb` | {'int': 7482} |
| `processes` | {'int': 7482} |
| `pssFallbackProcesses` | {'int': 7482} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7482} |
| `boundedLogPssKb` | {'int': 7482} |
| `boxNodeOtherPssKb` | {'int': 7482} |
| `cookiePersistPssKb` | {'int': 7482} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7482} |
| `execDaemonWindowProcesses` | {'int': 7482} |
| `execDaemonWindowPssKb` | {'int': 7482} |
| `kind` | {'str': 7482} |
| `playwrightServerPssKb` | {'int': 7482} |
| `playwrightWorkerPssKb` | {'int': 7482} |
| `sandHostPssKb` | {'int': 7482} |
| `sessionSyncPssKb` | {'int': 7482} |
| `supervisorPssKb` | {'int': 7482} |
| `uaGovernorPssKb` | {'int': 7482} |
| `unrecognizedNodeProcesses` | {'int': 7482} |
| `unrecognizedNodePssKb` | {'int': 7482} |
| `webBotAuthPssKb` | {'int': 7482} |
| `windowRouterPssKb` | {'int': 7482} |
| `xfcePanelPssKb` | {'int': 7482} |
| `xvfbPssKb` | {'int': 7482} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1660} |
| `kind` | {'str': 1660} |
| `source` | {'str': 1660} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7482 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
