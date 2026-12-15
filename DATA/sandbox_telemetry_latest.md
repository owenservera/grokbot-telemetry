# sandbox_telemetry_parse — 2026-12-15 11:04:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2522555 lines=5538
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2461 |
| `process_role_sample` | 2461 |
| `store_fuse_start` | 608 |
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
| `chromeBrowserPssKb` | {'int': 2461} |
| `chromeGpuPssKb` | {'int': 2461} |
| `chromeOtherPssKb` | {'int': 2461} |
| `chromeProcesses` | {'int': 2461} |
| `chromeProfiles` | {'int': 2461} |
| `chromeRendererMaxPssKb` | {'int': 2461} |
| `chromeRendererPssKb` | {'int': 2461} |
| `chromeRenderers` | {'int': 2461} |
| `chromeTabs` | {'int': 2461} |
| `chromeTabsProbedProfiles` | {'int': 2461} |
| `chromeUtilityPssKb` | {'int': 2461} |
| `desktopPssKb` | {'int': 2461} |
| `hostPssKb` | {'int': 2461} |
| `kind` | {'str': 2461} |
| `memAvailableKb` | {'int': 2461} |
| `memTotalKb` | {'int': 2461} |
| `otherPssKb` | {'int': 2461} |
| `processes` | {'int': 2461} |
| `pssFallbackProcesses` | {'int': 2461} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2461} |
| `boundedLogPssKb` | {'int': 2461} |
| `boxNodeOtherPssKb` | {'int': 2461} |
| `cookiePersistPssKb` | {'int': 2461} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2461} |
| `execDaemonWindowProcesses` | {'int': 2461} |
| `execDaemonWindowPssKb` | {'int': 2461} |
| `kind` | {'str': 2461} |
| `playwrightServerPssKb` | {'int': 2461} |
| `playwrightWorkerPssKb` | {'int': 2461} |
| `sandHostPssKb` | {'int': 2461} |
| `sessionSyncPssKb` | {'int': 2461} |
| `supervisorPssKb` | {'int': 2461} |
| `uaGovernorPssKb` | {'int': 2461} |
| `unrecognizedNodeProcesses` | {'int': 2461} |
| `unrecognizedNodePssKb` | {'int': 2461} |
| `webBotAuthPssKb` | {'int': 2461} |
| `windowRouterPssKb` | {'int': 2461} |
| `xfcePanelPssKb` | {'int': 2461} |
| `xvfbPssKb` | {'int': 2461} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 608} |
| `kind` | {'str': 608} |
| `source` | {'str': 608} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2461 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
