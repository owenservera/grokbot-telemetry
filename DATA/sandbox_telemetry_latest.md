# sandbox_telemetry_parse — 2026-12-23 01:04:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8063148 lines=17497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7865 |
| `process_role_sample` | 7865 |
| `store_fuse_start` | 1755 |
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
| `chromeBrowserPssKb` | {'int': 7865} |
| `chromeGpuPssKb` | {'int': 7865} |
| `chromeOtherPssKb` | {'int': 7865} |
| `chromeProcesses` | {'int': 7865} |
| `chromeProfiles` | {'int': 7865} |
| `chromeRendererMaxPssKb` | {'int': 7865} |
| `chromeRendererPssKb` | {'int': 7865} |
| `chromeRenderers` | {'int': 7865} |
| `chromeTabs` | {'int': 7865} |
| `chromeTabsProbedProfiles` | {'int': 7865} |
| `chromeUtilityPssKb` | {'int': 7865} |
| `desktopPssKb` | {'int': 7865} |
| `hostPssKb` | {'int': 7865} |
| `kind` | {'str': 7865} |
| `memAvailableKb` | {'int': 7865} |
| `memTotalKb` | {'int': 7865} |
| `otherPssKb` | {'int': 7865} |
| `processes` | {'int': 7865} |
| `pssFallbackProcesses` | {'int': 7865} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7865} |
| `boundedLogPssKb` | {'int': 7865} |
| `boxNodeOtherPssKb` | {'int': 7865} |
| `cookiePersistPssKb` | {'int': 7865} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7865} |
| `execDaemonWindowProcesses` | {'int': 7865} |
| `execDaemonWindowPssKb` | {'int': 7865} |
| `kind` | {'str': 7865} |
| `playwrightServerPssKb` | {'int': 7865} |
| `playwrightWorkerPssKb` | {'int': 7865} |
| `sandHostPssKb` | {'int': 7865} |
| `sessionSyncPssKb` | {'int': 7865} |
| `supervisorPssKb` | {'int': 7865} |
| `uaGovernorPssKb` | {'int': 7865} |
| `unrecognizedNodeProcesses` | {'int': 7865} |
| `unrecognizedNodePssKb` | {'int': 7865} |
| `webBotAuthPssKb` | {'int': 7865} |
| `windowRouterPssKb` | {'int': 7865} |
| `xfcePanelPssKb` | {'int': 7865} |
| `xvfbPssKb` | {'int': 7865} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1755} |
| `kind` | {'str': 1755} |
| `source` | {'str': 1755} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7865 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
