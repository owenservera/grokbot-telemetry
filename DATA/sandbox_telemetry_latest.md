# sandbox_telemetry_parse — 2026-12-16 05:27:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3322312 lines=7270
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3239 |
| `process_role_sample` | 3239 |
| `store_fuse_start` | 782 |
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
| `chromeBrowserPssKb` | {'int': 3239} |
| `chromeGpuPssKb` | {'int': 3239} |
| `chromeOtherPssKb` | {'int': 3239} |
| `chromeProcesses` | {'int': 3239} |
| `chromeProfiles` | {'int': 3239} |
| `chromeRendererMaxPssKb` | {'int': 3239} |
| `chromeRendererPssKb` | {'int': 3239} |
| `chromeRenderers` | {'int': 3239} |
| `chromeTabs` | {'int': 3239} |
| `chromeTabsProbedProfiles` | {'int': 3239} |
| `chromeUtilityPssKb` | {'int': 3239} |
| `desktopPssKb` | {'int': 3239} |
| `hostPssKb` | {'int': 3239} |
| `kind` | {'str': 3239} |
| `memAvailableKb` | {'int': 3239} |
| `memTotalKb` | {'int': 3239} |
| `otherPssKb` | {'int': 3239} |
| `processes` | {'int': 3239} |
| `pssFallbackProcesses` | {'int': 3239} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3239} |
| `boundedLogPssKb` | {'int': 3239} |
| `boxNodeOtherPssKb` | {'int': 3239} |
| `cookiePersistPssKb` | {'int': 3239} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3239} |
| `execDaemonWindowProcesses` | {'int': 3239} |
| `execDaemonWindowPssKb` | {'int': 3239} |
| `kind` | {'str': 3239} |
| `playwrightServerPssKb` | {'int': 3239} |
| `playwrightWorkerPssKb` | {'int': 3239} |
| `sandHostPssKb` | {'int': 3239} |
| `sessionSyncPssKb` | {'int': 3239} |
| `supervisorPssKb` | {'int': 3239} |
| `uaGovernorPssKb` | {'int': 3239} |
| `unrecognizedNodeProcesses` | {'int': 3239} |
| `unrecognizedNodePssKb` | {'int': 3239} |
| `webBotAuthPssKb` | {'int': 3239} |
| `windowRouterPssKb` | {'int': 3239} |
| `xfcePanelPssKb` | {'int': 3239} |
| `xvfbPssKb` | {'int': 3239} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 782} |
| `kind` | {'str': 782} |
| `source` | {'str': 782} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3239 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
