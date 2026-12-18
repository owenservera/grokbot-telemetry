# sandbox_telemetry_parse — 2026-12-18 10:15:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5701122 lines=12365
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5560 |
| `process_role_sample` | 5560 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5560} |
| `chromeGpuPssKb` | {'int': 5560} |
| `chromeOtherPssKb` | {'int': 5560} |
| `chromeProcesses` | {'int': 5560} |
| `chromeProfiles` | {'int': 5560} |
| `chromeRendererMaxPssKb` | {'int': 5560} |
| `chromeRendererPssKb` | {'int': 5560} |
| `chromeRenderers` | {'int': 5560} |
| `chromeTabs` | {'int': 5560} |
| `chromeTabsProbedProfiles` | {'int': 5560} |
| `chromeUtilityPssKb` | {'int': 5560} |
| `desktopPssKb` | {'int': 5560} |
| `hostPssKb` | {'int': 5560} |
| `kind` | {'str': 5560} |
| `memAvailableKb` | {'int': 5560} |
| `memTotalKb` | {'int': 5560} |
| `otherPssKb` | {'int': 5560} |
| `processes` | {'int': 5560} |
| `pssFallbackProcesses` | {'int': 5560} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5560} |
| `boundedLogPssKb` | {'int': 5560} |
| `boxNodeOtherPssKb` | {'int': 5560} |
| `cookiePersistPssKb` | {'int': 5560} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5560} |
| `execDaemonWindowProcesses` | {'int': 5560} |
| `execDaemonWindowPssKb` | {'int': 5560} |
| `kind` | {'str': 5560} |
| `playwrightServerPssKb` | {'int': 5560} |
| `playwrightWorkerPssKb` | {'int': 5560} |
| `sandHostPssKb` | {'int': 5560} |
| `sessionSyncPssKb` | {'int': 5560} |
| `supervisorPssKb` | {'int': 5560} |
| `uaGovernorPssKb` | {'int': 5560} |
| `unrecognizedNodeProcesses` | {'int': 5560} |
| `unrecognizedNodePssKb` | {'int': 5560} |
| `webBotAuthPssKb` | {'int': 5560} |
| `windowRouterPssKb` | {'int': 5560} |
| `xfcePanelPssKb` | {'int': 5560} |
| `xvfbPssKb` | {'int': 5560} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5560 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
