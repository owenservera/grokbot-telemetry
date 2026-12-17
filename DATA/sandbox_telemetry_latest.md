# sandbox_telemetry_parse — 2026-12-18 00:00:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5252904 lines=11402
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5121 |
| `process_role_sample` | 5121 |
| `store_fuse_start` | 1150 |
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
| `chromeBrowserPssKb` | {'int': 5121} |
| `chromeGpuPssKb` | {'int': 5121} |
| `chromeOtherPssKb` | {'int': 5121} |
| `chromeProcesses` | {'int': 5121} |
| `chromeProfiles` | {'int': 5121} |
| `chromeRendererMaxPssKb` | {'int': 5121} |
| `chromeRendererPssKb` | {'int': 5121} |
| `chromeRenderers` | {'int': 5121} |
| `chromeTabs` | {'int': 5121} |
| `chromeTabsProbedProfiles` | {'int': 5121} |
| `chromeUtilityPssKb` | {'int': 5121} |
| `desktopPssKb` | {'int': 5121} |
| `hostPssKb` | {'int': 5121} |
| `kind` | {'str': 5121} |
| `memAvailableKb` | {'int': 5121} |
| `memTotalKb` | {'int': 5121} |
| `otherPssKb` | {'int': 5121} |
| `processes` | {'int': 5121} |
| `pssFallbackProcesses` | {'int': 5121} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5121} |
| `boundedLogPssKb` | {'int': 5121} |
| `boxNodeOtherPssKb` | {'int': 5121} |
| `cookiePersistPssKb` | {'int': 5121} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5121} |
| `execDaemonWindowProcesses` | {'int': 5121} |
| `execDaemonWindowPssKb` | {'int': 5121} |
| `kind` | {'str': 5121} |
| `playwrightServerPssKb` | {'int': 5121} |
| `playwrightWorkerPssKb` | {'int': 5121} |
| `sandHostPssKb` | {'int': 5121} |
| `sessionSyncPssKb` | {'int': 5121} |
| `supervisorPssKb` | {'int': 5121} |
| `uaGovernorPssKb` | {'int': 5121} |
| `unrecognizedNodeProcesses` | {'int': 5121} |
| `unrecognizedNodePssKb` | {'int': 5121} |
| `webBotAuthPssKb` | {'int': 5121} |
| `windowRouterPssKb` | {'int': 5121} |
| `xfcePanelPssKb` | {'int': 5121} |
| `xvfbPssKb` | {'int': 5121} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1150} |
| `kind` | {'str': 1150} |
| `source` | {'str': 1150} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5121 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
