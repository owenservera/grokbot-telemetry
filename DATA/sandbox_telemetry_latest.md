# sandbox_telemetry_parse — 2026-12-16 22:53:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4102577 lines=8934
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4000 |
| `process_role_sample` | 4000 |
| `store_fuse_start` | 924 |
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
| `chromeBrowserPssKb` | {'int': 4000} |
| `chromeGpuPssKb` | {'int': 4000} |
| `chromeOtherPssKb` | {'int': 4000} |
| `chromeProcesses` | {'int': 4000} |
| `chromeProfiles` | {'int': 4000} |
| `chromeRendererMaxPssKb` | {'int': 4000} |
| `chromeRendererPssKb` | {'int': 4000} |
| `chromeRenderers` | {'int': 4000} |
| `chromeTabs` | {'int': 4000} |
| `chromeTabsProbedProfiles` | {'int': 4000} |
| `chromeUtilityPssKb` | {'int': 4000} |
| `desktopPssKb` | {'int': 4000} |
| `hostPssKb` | {'int': 4000} |
| `kind` | {'str': 4000} |
| `memAvailableKb` | {'int': 4000} |
| `memTotalKb` | {'int': 4000} |
| `otherPssKb` | {'int': 4000} |
| `processes` | {'int': 4000} |
| `pssFallbackProcesses` | {'int': 4000} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4000} |
| `boundedLogPssKb` | {'int': 4000} |
| `boxNodeOtherPssKb` | {'int': 4000} |
| `cookiePersistPssKb` | {'int': 4000} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4000} |
| `execDaemonWindowProcesses` | {'int': 4000} |
| `execDaemonWindowPssKb` | {'int': 4000} |
| `kind` | {'str': 4000} |
| `playwrightServerPssKb` | {'int': 4000} |
| `playwrightWorkerPssKb` | {'int': 4000} |
| `sandHostPssKb` | {'int': 4000} |
| `sessionSyncPssKb` | {'int': 4000} |
| `supervisorPssKb` | {'int': 4000} |
| `uaGovernorPssKb` | {'int': 4000} |
| `unrecognizedNodeProcesses` | {'int': 4000} |
| `unrecognizedNodePssKb` | {'int': 4000} |
| `webBotAuthPssKb` | {'int': 4000} |
| `windowRouterPssKb` | {'int': 4000} |
| `xfcePanelPssKb` | {'int': 4000} |
| `xvfbPssKb` | {'int': 4000} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 924} |
| `kind` | {'str': 924} |
| `source` | {'str': 924} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4000 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
