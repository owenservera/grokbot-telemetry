# sandbox_telemetry_parse — 2026-12-15 04:02:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2219187 lines=4877
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2166 |
| `process_role_sample` | 2166 |
| `store_fuse_start` | 537 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2166} |
| `chromeGpuPssKb` | {'int': 2166} |
| `chromeOtherPssKb` | {'int': 2166} |
| `chromeProcesses` | {'int': 2166} |
| `chromeProfiles` | {'int': 2166} |
| `chromeRendererMaxPssKb` | {'int': 2166} |
| `chromeRendererPssKb` | {'int': 2166} |
| `chromeRenderers` | {'int': 2166} |
| `chromeTabs` | {'int': 2166} |
| `chromeTabsProbedProfiles` | {'int': 2166} |
| `chromeUtilityPssKb` | {'int': 2166} |
| `desktopPssKb` | {'int': 2166} |
| `hostPssKb` | {'int': 2166} |
| `kind` | {'str': 2166} |
| `memAvailableKb` | {'int': 2166} |
| `memTotalKb` | {'int': 2166} |
| `otherPssKb` | {'int': 2166} |
| `processes` | {'int': 2166} |
| `pssFallbackProcesses` | {'int': 2166} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2166} |
| `boundedLogPssKb` | {'int': 2166} |
| `boxNodeOtherPssKb` | {'int': 2166} |
| `cookiePersistPssKb` | {'int': 2166} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2166} |
| `execDaemonWindowProcesses` | {'int': 2166} |
| `execDaemonWindowPssKb` | {'int': 2166} |
| `kind` | {'str': 2166} |
| `playwrightServerPssKb` | {'int': 2166} |
| `playwrightWorkerPssKb` | {'int': 2166} |
| `sandHostPssKb` | {'int': 2166} |
| `sessionSyncPssKb` | {'int': 2166} |
| `supervisorPssKb` | {'int': 2166} |
| `uaGovernorPssKb` | {'int': 2166} |
| `unrecognizedNodeProcesses` | {'int': 2166} |
| `unrecognizedNodePssKb` | {'int': 2166} |
| `webBotAuthPssKb` | {'int': 2166} |
| `windowRouterPssKb` | {'int': 2166} |
| `xfcePanelPssKb` | {'int': 2166} |
| `xvfbPssKb` | {'int': 2166} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 537} |
| `kind` | {'str': 537} |
| `source` | {'str': 537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2166 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
