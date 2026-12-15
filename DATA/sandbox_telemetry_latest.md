# sandbox_telemetry_parse — 2026-12-15 22:12:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3017498 lines=6605
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2943 |
| `process_role_sample` | 2943 |
| `store_fuse_start` | 709 |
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
| `chromeBrowserPssKb` | {'int': 2943} |
| `chromeGpuPssKb` | {'int': 2943} |
| `chromeOtherPssKb` | {'int': 2943} |
| `chromeProcesses` | {'int': 2943} |
| `chromeProfiles` | {'int': 2943} |
| `chromeRendererMaxPssKb` | {'int': 2943} |
| `chromeRendererPssKb` | {'int': 2943} |
| `chromeRenderers` | {'int': 2943} |
| `chromeTabs` | {'int': 2943} |
| `chromeTabsProbedProfiles` | {'int': 2943} |
| `chromeUtilityPssKb` | {'int': 2943} |
| `desktopPssKb` | {'int': 2943} |
| `hostPssKb` | {'int': 2943} |
| `kind` | {'str': 2943} |
| `memAvailableKb` | {'int': 2943} |
| `memTotalKb` | {'int': 2943} |
| `otherPssKb` | {'int': 2943} |
| `processes` | {'int': 2943} |
| `pssFallbackProcesses` | {'int': 2943} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2943} |
| `boundedLogPssKb` | {'int': 2943} |
| `boxNodeOtherPssKb` | {'int': 2943} |
| `cookiePersistPssKb` | {'int': 2943} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2943} |
| `execDaemonWindowProcesses` | {'int': 2943} |
| `execDaemonWindowPssKb` | {'int': 2943} |
| `kind` | {'str': 2943} |
| `playwrightServerPssKb` | {'int': 2943} |
| `playwrightWorkerPssKb` | {'int': 2943} |
| `sandHostPssKb` | {'int': 2943} |
| `sessionSyncPssKb` | {'int': 2943} |
| `supervisorPssKb` | {'int': 2943} |
| `uaGovernorPssKb` | {'int': 2943} |
| `unrecognizedNodeProcesses` | {'int': 2943} |
| `unrecognizedNodePssKb` | {'int': 2943} |
| `webBotAuthPssKb` | {'int': 2943} |
| `windowRouterPssKb` | {'int': 2943} |
| `xfcePanelPssKb` | {'int': 2943} |
| `xvfbPssKb` | {'int': 2943} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 709} |
| `kind` | {'str': 709} |
| `source` | {'str': 709} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2943 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
