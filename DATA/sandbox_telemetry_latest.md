# sandbox_telemetry_parse — 2026-12-15 19:43:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2895017 lines=6350
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2823 |
| `process_role_sample` | 2823 |
| `store_fuse_start` | 694 |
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
| `chromeBrowserPssKb` | {'int': 2823} |
| `chromeGpuPssKb` | {'int': 2823} |
| `chromeOtherPssKb` | {'int': 2823} |
| `chromeProcesses` | {'int': 2823} |
| `chromeProfiles` | {'int': 2823} |
| `chromeRendererMaxPssKb` | {'int': 2823} |
| `chromeRendererPssKb` | {'int': 2823} |
| `chromeRenderers` | {'int': 2823} |
| `chromeTabs` | {'int': 2823} |
| `chromeTabsProbedProfiles` | {'int': 2823} |
| `chromeUtilityPssKb` | {'int': 2823} |
| `desktopPssKb` | {'int': 2823} |
| `hostPssKb` | {'int': 2823} |
| `kind` | {'str': 2823} |
| `memAvailableKb` | {'int': 2823} |
| `memTotalKb` | {'int': 2823} |
| `otherPssKb` | {'int': 2823} |
| `processes` | {'int': 2823} |
| `pssFallbackProcesses` | {'int': 2823} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2823} |
| `boundedLogPssKb` | {'int': 2823} |
| `boxNodeOtherPssKb` | {'int': 2823} |
| `cookiePersistPssKb` | {'int': 2823} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2823} |
| `execDaemonWindowProcesses` | {'int': 2823} |
| `execDaemonWindowPssKb` | {'int': 2823} |
| `kind` | {'str': 2823} |
| `playwrightServerPssKb` | {'int': 2823} |
| `playwrightWorkerPssKb` | {'int': 2823} |
| `sandHostPssKb` | {'int': 2823} |
| `sessionSyncPssKb` | {'int': 2823} |
| `supervisorPssKb` | {'int': 2823} |
| `uaGovernorPssKb` | {'int': 2823} |
| `unrecognizedNodeProcesses` | {'int': 2823} |
| `unrecognizedNodePssKb` | {'int': 2823} |
| `webBotAuthPssKb` | {'int': 2823} |
| `windowRouterPssKb` | {'int': 2823} |
| `xfcePanelPssKb` | {'int': 2823} |
| `xvfbPssKb` | {'int': 2823} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 694} |
| `kind` | {'str': 694} |
| `source` | {'str': 694} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2823 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
