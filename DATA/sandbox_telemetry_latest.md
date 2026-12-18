# sandbox_telemetry_parse — 2026-12-18 07:08:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5562468 lines=12068
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5424 |
| `process_role_sample` | 5424 |
| `store_fuse_start` | 1210 |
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
| `chromeBrowserPssKb` | {'int': 5424} |
| `chromeGpuPssKb` | {'int': 5424} |
| `chromeOtherPssKb` | {'int': 5424} |
| `chromeProcesses` | {'int': 5424} |
| `chromeProfiles` | {'int': 5424} |
| `chromeRendererMaxPssKb` | {'int': 5424} |
| `chromeRendererPssKb` | {'int': 5424} |
| `chromeRenderers` | {'int': 5424} |
| `chromeTabs` | {'int': 5424} |
| `chromeTabsProbedProfiles` | {'int': 5424} |
| `chromeUtilityPssKb` | {'int': 5424} |
| `desktopPssKb` | {'int': 5424} |
| `hostPssKb` | {'int': 5424} |
| `kind` | {'str': 5424} |
| `memAvailableKb` | {'int': 5424} |
| `memTotalKb` | {'int': 5424} |
| `otherPssKb` | {'int': 5424} |
| `processes` | {'int': 5424} |
| `pssFallbackProcesses` | {'int': 5424} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5424} |
| `boundedLogPssKb` | {'int': 5424} |
| `boxNodeOtherPssKb` | {'int': 5424} |
| `cookiePersistPssKb` | {'int': 5424} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5424} |
| `execDaemonWindowProcesses` | {'int': 5424} |
| `execDaemonWindowPssKb` | {'int': 5424} |
| `kind` | {'str': 5424} |
| `playwrightServerPssKb` | {'int': 5424} |
| `playwrightWorkerPssKb` | {'int': 5424} |
| `sandHostPssKb` | {'int': 5424} |
| `sessionSyncPssKb` | {'int': 5424} |
| `supervisorPssKb` | {'int': 5424} |
| `uaGovernorPssKb` | {'int': 5424} |
| `unrecognizedNodeProcesses` | {'int': 5424} |
| `unrecognizedNodePssKb` | {'int': 5424} |
| `webBotAuthPssKb` | {'int': 5424} |
| `windowRouterPssKb` | {'int': 5424} |
| `xfcePanelPssKb` | {'int': 5424} |
| `xvfbPssKb` | {'int': 5424} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1210} |
| `kind` | {'str': 1210} |
| `source` | {'str': 1210} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5424 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
