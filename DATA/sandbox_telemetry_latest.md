# sandbox_telemetry_parse — 2026-12-18 04:34:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5458012 lines=11839
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5322 |
| `process_role_sample` | 5322 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5322} |
| `chromeGpuPssKb` | {'int': 5322} |
| `chromeOtherPssKb` | {'int': 5322} |
| `chromeProcesses` | {'int': 5322} |
| `chromeProfiles` | {'int': 5322} |
| `chromeRendererMaxPssKb` | {'int': 5322} |
| `chromeRendererPssKb` | {'int': 5322} |
| `chromeRenderers` | {'int': 5322} |
| `chromeTabs` | {'int': 5322} |
| `chromeTabsProbedProfiles` | {'int': 5322} |
| `chromeUtilityPssKb` | {'int': 5322} |
| `desktopPssKb` | {'int': 5322} |
| `hostPssKb` | {'int': 5322} |
| `kind` | {'str': 5322} |
| `memAvailableKb` | {'int': 5322} |
| `memTotalKb` | {'int': 5322} |
| `otherPssKb` | {'int': 5322} |
| `processes` | {'int': 5322} |
| `pssFallbackProcesses` | {'int': 5322} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5322} |
| `boundedLogPssKb` | {'int': 5322} |
| `boxNodeOtherPssKb` | {'int': 5322} |
| `cookiePersistPssKb` | {'int': 5322} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5322} |
| `execDaemonWindowProcesses` | {'int': 5322} |
| `execDaemonWindowPssKb` | {'int': 5322} |
| `kind` | {'str': 5322} |
| `playwrightServerPssKb` | {'int': 5322} |
| `playwrightWorkerPssKb` | {'int': 5322} |
| `sandHostPssKb` | {'int': 5322} |
| `sessionSyncPssKb` | {'int': 5322} |
| `supervisorPssKb` | {'int': 5322} |
| `uaGovernorPssKb` | {'int': 5322} |
| `unrecognizedNodeProcesses` | {'int': 5322} |
| `unrecognizedNodePssKb` | {'int': 5322} |
| `webBotAuthPssKb` | {'int': 5322} |
| `windowRouterPssKb` | {'int': 5322} |
| `xfcePanelPssKb` | {'int': 5322} |
| `xvfbPssKb` | {'int': 5322} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5322 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
