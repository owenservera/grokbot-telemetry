# sandbox_telemetry_parse — 2026-12-18 04:01:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5428691 lines=11779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5293 |
| `process_role_sample` | 5293 |
| `store_fuse_start` | 1183 |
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
| `chromeBrowserPssKb` | {'int': 5293} |
| `chromeGpuPssKb` | {'int': 5293} |
| `chromeOtherPssKb` | {'int': 5293} |
| `chromeProcesses` | {'int': 5293} |
| `chromeProfiles` | {'int': 5293} |
| `chromeRendererMaxPssKb` | {'int': 5293} |
| `chromeRendererPssKb` | {'int': 5293} |
| `chromeRenderers` | {'int': 5293} |
| `chromeTabs` | {'int': 5293} |
| `chromeTabsProbedProfiles` | {'int': 5293} |
| `chromeUtilityPssKb` | {'int': 5293} |
| `desktopPssKb` | {'int': 5293} |
| `hostPssKb` | {'int': 5293} |
| `kind` | {'str': 5293} |
| `memAvailableKb` | {'int': 5293} |
| `memTotalKb` | {'int': 5293} |
| `otherPssKb` | {'int': 5293} |
| `processes` | {'int': 5293} |
| `pssFallbackProcesses` | {'int': 5293} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5293} |
| `boundedLogPssKb` | {'int': 5293} |
| `boxNodeOtherPssKb` | {'int': 5293} |
| `cookiePersistPssKb` | {'int': 5293} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5293} |
| `execDaemonWindowProcesses` | {'int': 5293} |
| `execDaemonWindowPssKb` | {'int': 5293} |
| `kind` | {'str': 5293} |
| `playwrightServerPssKb` | {'int': 5293} |
| `playwrightWorkerPssKb` | {'int': 5293} |
| `sandHostPssKb` | {'int': 5293} |
| `sessionSyncPssKb` | {'int': 5293} |
| `supervisorPssKb` | {'int': 5293} |
| `uaGovernorPssKb` | {'int': 5293} |
| `unrecognizedNodeProcesses` | {'int': 5293} |
| `unrecognizedNodePssKb` | {'int': 5293} |
| `webBotAuthPssKb` | {'int': 5293} |
| `windowRouterPssKb` | {'int': 5293} |
| `xfcePanelPssKb` | {'int': 5293} |
| `xvfbPssKb` | {'int': 5293} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1183} |
| `kind` | {'str': 1183} |
| `source` | {'str': 1183} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5293 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
