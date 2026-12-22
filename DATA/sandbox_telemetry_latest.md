# sandbox_telemetry_parse — 2026-12-22 06:06:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7305184 lines=15840
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7129 |
| `process_role_sample` | 7129 |
| `store_fuse_start` | 1570 |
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
| `chromeBrowserPssKb` | {'int': 7129} |
| `chromeGpuPssKb` | {'int': 7129} |
| `chromeOtherPssKb` | {'int': 7129} |
| `chromeProcesses` | {'int': 7129} |
| `chromeProfiles` | {'int': 7129} |
| `chromeRendererMaxPssKb` | {'int': 7129} |
| `chromeRendererPssKb` | {'int': 7129} |
| `chromeRenderers` | {'int': 7129} |
| `chromeTabs` | {'int': 7129} |
| `chromeTabsProbedProfiles` | {'int': 7129} |
| `chromeUtilityPssKb` | {'int': 7129} |
| `desktopPssKb` | {'int': 7129} |
| `hostPssKb` | {'int': 7129} |
| `kind` | {'str': 7129} |
| `memAvailableKb` | {'int': 7129} |
| `memTotalKb` | {'int': 7129} |
| `otherPssKb` | {'int': 7129} |
| `processes` | {'int': 7129} |
| `pssFallbackProcesses` | {'int': 7129} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7129} |
| `boundedLogPssKb` | {'int': 7129} |
| `boxNodeOtherPssKb` | {'int': 7129} |
| `cookiePersistPssKb` | {'int': 7129} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7129} |
| `execDaemonWindowProcesses` | {'int': 7129} |
| `execDaemonWindowPssKb` | {'int': 7129} |
| `kind` | {'str': 7129} |
| `playwrightServerPssKb` | {'int': 7129} |
| `playwrightWorkerPssKb` | {'int': 7129} |
| `sandHostPssKb` | {'int': 7129} |
| `sessionSyncPssKb` | {'int': 7129} |
| `supervisorPssKb` | {'int': 7129} |
| `uaGovernorPssKb` | {'int': 7129} |
| `unrecognizedNodeProcesses` | {'int': 7129} |
| `unrecognizedNodePssKb` | {'int': 7129} |
| `webBotAuthPssKb` | {'int': 7129} |
| `windowRouterPssKb` | {'int': 7129} |
| `xfcePanelPssKb` | {'int': 7129} |
| `xvfbPssKb` | {'int': 7129} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1570} |
| `kind` | {'str': 1570} |
| `source` | {'str': 1570} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7129 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
