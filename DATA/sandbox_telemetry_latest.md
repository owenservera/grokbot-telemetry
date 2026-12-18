# sandbox_telemetry_parse — 2026-12-18 14:53:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5886587 lines=12771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5741 |
| `process_role_sample` | 5741 |
| `store_fuse_start` | 1279 |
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
| `chromeBrowserPssKb` | {'int': 5741} |
| `chromeGpuPssKb` | {'int': 5741} |
| `chromeOtherPssKb` | {'int': 5741} |
| `chromeProcesses` | {'int': 5741} |
| `chromeProfiles` | {'int': 5741} |
| `chromeRendererMaxPssKb` | {'int': 5741} |
| `chromeRendererPssKb` | {'int': 5741} |
| `chromeRenderers` | {'int': 5741} |
| `chromeTabs` | {'int': 5741} |
| `chromeTabsProbedProfiles` | {'int': 5741} |
| `chromeUtilityPssKb` | {'int': 5741} |
| `desktopPssKb` | {'int': 5741} |
| `hostPssKb` | {'int': 5741} |
| `kind` | {'str': 5741} |
| `memAvailableKb` | {'int': 5741} |
| `memTotalKb` | {'int': 5741} |
| `otherPssKb` | {'int': 5741} |
| `processes` | {'int': 5741} |
| `pssFallbackProcesses` | {'int': 5741} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5741} |
| `boundedLogPssKb` | {'int': 5741} |
| `boxNodeOtherPssKb` | {'int': 5741} |
| `cookiePersistPssKb` | {'int': 5741} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5741} |
| `execDaemonWindowProcesses` | {'int': 5741} |
| `execDaemonWindowPssKb` | {'int': 5741} |
| `kind` | {'str': 5741} |
| `playwrightServerPssKb` | {'int': 5741} |
| `playwrightWorkerPssKb` | {'int': 5741} |
| `sandHostPssKb` | {'int': 5741} |
| `sessionSyncPssKb` | {'int': 5741} |
| `supervisorPssKb` | {'int': 5741} |
| `uaGovernorPssKb` | {'int': 5741} |
| `unrecognizedNodeProcesses` | {'int': 5741} |
| `unrecognizedNodePssKb` | {'int': 5741} |
| `webBotAuthPssKb` | {'int': 5741} |
| `windowRouterPssKb` | {'int': 5741} |
| `xfcePanelPssKb` | {'int': 5741} |
| `xvfbPssKb` | {'int': 5741} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1279} |
| `kind` | {'str': 1279} |
| `source` | {'str': 1279} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5741 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
