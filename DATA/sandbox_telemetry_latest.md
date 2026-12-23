# sandbox_telemetry_parse — 2026-12-23 04:47:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8218027 lines=17828
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8016 |
| `process_role_sample` | 8016 |
| `store_fuse_start` | 1784 |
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
| `chromeBrowserPssKb` | {'int': 8016} |
| `chromeGpuPssKb` | {'int': 8016} |
| `chromeOtherPssKb` | {'int': 8016} |
| `chromeProcesses` | {'int': 8016} |
| `chromeProfiles` | {'int': 8016} |
| `chromeRendererMaxPssKb` | {'int': 8016} |
| `chromeRendererPssKb` | {'int': 8016} |
| `chromeRenderers` | {'int': 8016} |
| `chromeTabs` | {'int': 8016} |
| `chromeTabsProbedProfiles` | {'int': 8016} |
| `chromeUtilityPssKb` | {'int': 8016} |
| `desktopPssKb` | {'int': 8016} |
| `hostPssKb` | {'int': 8016} |
| `kind` | {'str': 8016} |
| `memAvailableKb` | {'int': 8016} |
| `memTotalKb` | {'int': 8016} |
| `otherPssKb` | {'int': 8016} |
| `processes` | {'int': 8016} |
| `pssFallbackProcesses` | {'int': 8016} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8016} |
| `boundedLogPssKb` | {'int': 8016} |
| `boxNodeOtherPssKb` | {'int': 8016} |
| `cookiePersistPssKb` | {'int': 8016} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8016} |
| `execDaemonWindowProcesses` | {'int': 8016} |
| `execDaemonWindowPssKb` | {'int': 8016} |
| `kind` | {'str': 8016} |
| `playwrightServerPssKb` | {'int': 8016} |
| `playwrightWorkerPssKb` | {'int': 8016} |
| `sandHostPssKb` | {'int': 8016} |
| `sessionSyncPssKb` | {'int': 8016} |
| `supervisorPssKb` | {'int': 8016} |
| `uaGovernorPssKb` | {'int': 8016} |
| `unrecognizedNodeProcesses` | {'int': 8016} |
| `unrecognizedNodePssKb` | {'int': 8016} |
| `webBotAuthPssKb` | {'int': 8016} |
| `windowRouterPssKb` | {'int': 8016} |
| `xfcePanelPssKb` | {'int': 8016} |
| `xvfbPssKb` | {'int': 8016} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1784} |
| `kind` | {'str': 1784} |
| `source` | {'str': 1784} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8016 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
