# sandbox_telemetry_parse — 2026-12-17 08:29:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4554960 lines=9902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4441 |
| `process_role_sample` | 4441 |
| `store_fuse_start` | 1010 |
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
| `chromeBrowserPssKb` | {'int': 4441} |
| `chromeGpuPssKb` | {'int': 4441} |
| `chromeOtherPssKb` | {'int': 4441} |
| `chromeProcesses` | {'int': 4441} |
| `chromeProfiles` | {'int': 4441} |
| `chromeRendererMaxPssKb` | {'int': 4441} |
| `chromeRendererPssKb` | {'int': 4441} |
| `chromeRenderers` | {'int': 4441} |
| `chromeTabs` | {'int': 4441} |
| `chromeTabsProbedProfiles` | {'int': 4441} |
| `chromeUtilityPssKb` | {'int': 4441} |
| `desktopPssKb` | {'int': 4441} |
| `hostPssKb` | {'int': 4441} |
| `kind` | {'str': 4441} |
| `memAvailableKb` | {'int': 4441} |
| `memTotalKb` | {'int': 4441} |
| `otherPssKb` | {'int': 4441} |
| `processes` | {'int': 4441} |
| `pssFallbackProcesses` | {'int': 4441} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4441} |
| `boundedLogPssKb` | {'int': 4441} |
| `boxNodeOtherPssKb` | {'int': 4441} |
| `cookiePersistPssKb` | {'int': 4441} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4441} |
| `execDaemonWindowProcesses` | {'int': 4441} |
| `execDaemonWindowPssKb` | {'int': 4441} |
| `kind` | {'str': 4441} |
| `playwrightServerPssKb` | {'int': 4441} |
| `playwrightWorkerPssKb` | {'int': 4441} |
| `sandHostPssKb` | {'int': 4441} |
| `sessionSyncPssKb` | {'int': 4441} |
| `supervisorPssKb` | {'int': 4441} |
| `uaGovernorPssKb` | {'int': 4441} |
| `unrecognizedNodeProcesses` | {'int': 4441} |
| `unrecognizedNodePssKb` | {'int': 4441} |
| `webBotAuthPssKb` | {'int': 4441} |
| `windowRouterPssKb` | {'int': 4441} |
| `xfcePanelPssKb` | {'int': 4441} |
| `xvfbPssKb` | {'int': 4441} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1010} |
| `kind` | {'str': 1010} |
| `source` | {'str': 1010} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4441 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
