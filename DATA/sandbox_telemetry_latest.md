# sandbox_telemetry_parse — 2026-12-23 07:54:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8373098 lines=18150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8168 |
| `process_role_sample` | 8168 |
| `store_fuse_start` | 1802 |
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
| `chromeBrowserPssKb` | {'int': 8168} |
| `chromeGpuPssKb` | {'int': 8168} |
| `chromeOtherPssKb` | {'int': 8168} |
| `chromeProcesses` | {'int': 8168} |
| `chromeProfiles` | {'int': 8168} |
| `chromeRendererMaxPssKb` | {'int': 8168} |
| `chromeRendererPssKb` | {'int': 8168} |
| `chromeRenderers` | {'int': 8168} |
| `chromeTabs` | {'int': 8168} |
| `chromeTabsProbedProfiles` | {'int': 8168} |
| `chromeUtilityPssKb` | {'int': 8168} |
| `desktopPssKb` | {'int': 8168} |
| `hostPssKb` | {'int': 8168} |
| `kind` | {'str': 8168} |
| `memAvailableKb` | {'int': 8168} |
| `memTotalKb` | {'int': 8168} |
| `otherPssKb` | {'int': 8168} |
| `processes` | {'int': 8168} |
| `pssFallbackProcesses` | {'int': 8168} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8168} |
| `boundedLogPssKb` | {'int': 8168} |
| `boxNodeOtherPssKb` | {'int': 8168} |
| `cookiePersistPssKb` | {'int': 8168} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8168} |
| `execDaemonWindowProcesses` | {'int': 8168} |
| `execDaemonWindowPssKb` | {'int': 8168} |
| `kind` | {'str': 8168} |
| `playwrightServerPssKb` | {'int': 8168} |
| `playwrightWorkerPssKb` | {'int': 8168} |
| `sandHostPssKb` | {'int': 8168} |
| `sessionSyncPssKb` | {'int': 8168} |
| `supervisorPssKb` | {'int': 8168} |
| `uaGovernorPssKb` | {'int': 8168} |
| `unrecognizedNodeProcesses` | {'int': 8168} |
| `unrecognizedNodePssKb` | {'int': 8168} |
| `webBotAuthPssKb` | {'int': 8168} |
| `windowRouterPssKb` | {'int': 8168} |
| `xfcePanelPssKb` | {'int': 8168} |
| `xvfbPssKb` | {'int': 8168} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8168 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
