# sandbox_telemetry_parse — 2026-12-18 04:57:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5472319 lines=11870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5336 |
| `process_role_sample` | 5336 |
| `store_fuse_start` | 1188 |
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
| `chromeBrowserPssKb` | {'int': 5336} |
| `chromeGpuPssKb` | {'int': 5336} |
| `chromeOtherPssKb` | {'int': 5336} |
| `chromeProcesses` | {'int': 5336} |
| `chromeProfiles` | {'int': 5336} |
| `chromeRendererMaxPssKb` | {'int': 5336} |
| `chromeRendererPssKb` | {'int': 5336} |
| `chromeRenderers` | {'int': 5336} |
| `chromeTabs` | {'int': 5336} |
| `chromeTabsProbedProfiles` | {'int': 5336} |
| `chromeUtilityPssKb` | {'int': 5336} |
| `desktopPssKb` | {'int': 5336} |
| `hostPssKb` | {'int': 5336} |
| `kind` | {'str': 5336} |
| `memAvailableKb` | {'int': 5336} |
| `memTotalKb` | {'int': 5336} |
| `otherPssKb` | {'int': 5336} |
| `processes` | {'int': 5336} |
| `pssFallbackProcesses` | {'int': 5336} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5336} |
| `boundedLogPssKb` | {'int': 5336} |
| `boxNodeOtherPssKb` | {'int': 5336} |
| `cookiePersistPssKb` | {'int': 5336} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5336} |
| `execDaemonWindowProcesses` | {'int': 5336} |
| `execDaemonWindowPssKb` | {'int': 5336} |
| `kind` | {'str': 5336} |
| `playwrightServerPssKb` | {'int': 5336} |
| `playwrightWorkerPssKb` | {'int': 5336} |
| `sandHostPssKb` | {'int': 5336} |
| `sessionSyncPssKb` | {'int': 5336} |
| `supervisorPssKb` | {'int': 5336} |
| `uaGovernorPssKb` | {'int': 5336} |
| `unrecognizedNodeProcesses` | {'int': 5336} |
| `unrecognizedNodePssKb` | {'int': 5336} |
| `webBotAuthPssKb` | {'int': 5336} |
| `windowRouterPssKb` | {'int': 5336} |
| `xfcePanelPssKb` | {'int': 5336} |
| `xvfbPssKb` | {'int': 5336} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1188} |
| `kind` | {'str': 1188} |
| `source` | {'str': 1188} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5336 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
