# sandbox_telemetry_parse — 2026-12-18 02:59:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5379663 lines=11673
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5245 |
| `process_role_sample` | 5245 |
| `store_fuse_start` | 1173 |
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
| `chromeBrowserPssKb` | {'int': 5245} |
| `chromeGpuPssKb` | {'int': 5245} |
| `chromeOtherPssKb` | {'int': 5245} |
| `chromeProcesses` | {'int': 5245} |
| `chromeProfiles` | {'int': 5245} |
| `chromeRendererMaxPssKb` | {'int': 5245} |
| `chromeRendererPssKb` | {'int': 5245} |
| `chromeRenderers` | {'int': 5245} |
| `chromeTabs` | {'int': 5245} |
| `chromeTabsProbedProfiles` | {'int': 5245} |
| `chromeUtilityPssKb` | {'int': 5245} |
| `desktopPssKb` | {'int': 5245} |
| `hostPssKb` | {'int': 5245} |
| `kind` | {'str': 5245} |
| `memAvailableKb` | {'int': 5245} |
| `memTotalKb` | {'int': 5245} |
| `otherPssKb` | {'int': 5245} |
| `processes` | {'int': 5245} |
| `pssFallbackProcesses` | {'int': 5245} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5245} |
| `boundedLogPssKb` | {'int': 5245} |
| `boxNodeOtherPssKb` | {'int': 5245} |
| `cookiePersistPssKb` | {'int': 5245} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5245} |
| `execDaemonWindowProcesses` | {'int': 5245} |
| `execDaemonWindowPssKb` | {'int': 5245} |
| `kind` | {'str': 5245} |
| `playwrightServerPssKb` | {'int': 5245} |
| `playwrightWorkerPssKb` | {'int': 5245} |
| `sandHostPssKb` | {'int': 5245} |
| `sessionSyncPssKb` | {'int': 5245} |
| `supervisorPssKb` | {'int': 5245} |
| `uaGovernorPssKb` | {'int': 5245} |
| `unrecognizedNodeProcesses` | {'int': 5245} |
| `unrecognizedNodePssKb` | {'int': 5245} |
| `webBotAuthPssKb` | {'int': 5245} |
| `windowRouterPssKb` | {'int': 5245} |
| `xfcePanelPssKb` | {'int': 5245} |
| `xvfbPssKb` | {'int': 5245} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1173} |
| `kind` | {'str': 1173} |
| `source` | {'str': 1173} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5245 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
