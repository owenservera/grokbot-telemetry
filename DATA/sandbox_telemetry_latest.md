# sandbox_telemetry_parse — 2026-12-23 08:13:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8388411 lines=18182
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8183 |
| `process_role_sample` | 8183 |
| `store_fuse_start` | 1804 |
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
| `chromeBrowserPssKb` | {'int': 8183} |
| `chromeGpuPssKb` | {'int': 8183} |
| `chromeOtherPssKb` | {'int': 8183} |
| `chromeProcesses` | {'int': 8183} |
| `chromeProfiles` | {'int': 8183} |
| `chromeRendererMaxPssKb` | {'int': 8183} |
| `chromeRendererPssKb` | {'int': 8183} |
| `chromeRenderers` | {'int': 8183} |
| `chromeTabs` | {'int': 8183} |
| `chromeTabsProbedProfiles` | {'int': 8183} |
| `chromeUtilityPssKb` | {'int': 8183} |
| `desktopPssKb` | {'int': 8183} |
| `hostPssKb` | {'int': 8183} |
| `kind` | {'str': 8183} |
| `memAvailableKb` | {'int': 8183} |
| `memTotalKb` | {'int': 8183} |
| `otherPssKb` | {'int': 8183} |
| `processes` | {'int': 8183} |
| `pssFallbackProcesses` | {'int': 8183} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8183} |
| `boundedLogPssKb` | {'int': 8183} |
| `boxNodeOtherPssKb` | {'int': 8183} |
| `cookiePersistPssKb` | {'int': 8183} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8183} |
| `execDaemonWindowProcesses` | {'int': 8183} |
| `execDaemonWindowPssKb` | {'int': 8183} |
| `kind` | {'str': 8183} |
| `playwrightServerPssKb` | {'int': 8183} |
| `playwrightWorkerPssKb` | {'int': 8183} |
| `sandHostPssKb` | {'int': 8183} |
| `sessionSyncPssKb` | {'int': 8183} |
| `supervisorPssKb` | {'int': 8183} |
| `uaGovernorPssKb` | {'int': 8183} |
| `unrecognizedNodeProcesses` | {'int': 8183} |
| `unrecognizedNodePssKb` | {'int': 8183} |
| `webBotAuthPssKb` | {'int': 8183} |
| `windowRouterPssKb` | {'int': 8183} |
| `xfcePanelPssKb` | {'int': 8183} |
| `xvfbPssKb` | {'int': 8183} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1804} |
| `kind` | {'str': 1804} |
| `source` | {'str': 1804} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8183 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
