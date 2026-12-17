# sandbox_telemetry_parse — 2026-12-17 17:29:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4966285 lines=10782
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4842 |
| `process_role_sample` | 4842 |
| `store_fuse_start` | 1088 |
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
| `chromeBrowserPssKb` | {'int': 4842} |
| `chromeGpuPssKb` | {'int': 4842} |
| `chromeOtherPssKb` | {'int': 4842} |
| `chromeProcesses` | {'int': 4842} |
| `chromeProfiles` | {'int': 4842} |
| `chromeRendererMaxPssKb` | {'int': 4842} |
| `chromeRendererPssKb` | {'int': 4842} |
| `chromeRenderers` | {'int': 4842} |
| `chromeTabs` | {'int': 4842} |
| `chromeTabsProbedProfiles` | {'int': 4842} |
| `chromeUtilityPssKb` | {'int': 4842} |
| `desktopPssKb` | {'int': 4842} |
| `hostPssKb` | {'int': 4842} |
| `kind` | {'str': 4842} |
| `memAvailableKb` | {'int': 4842} |
| `memTotalKb` | {'int': 4842} |
| `otherPssKb` | {'int': 4842} |
| `processes` | {'int': 4842} |
| `pssFallbackProcesses` | {'int': 4842} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4842} |
| `boundedLogPssKb` | {'int': 4842} |
| `boxNodeOtherPssKb` | {'int': 4842} |
| `cookiePersistPssKb` | {'int': 4842} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4842} |
| `execDaemonWindowProcesses` | {'int': 4842} |
| `execDaemonWindowPssKb` | {'int': 4842} |
| `kind` | {'str': 4842} |
| `playwrightServerPssKb` | {'int': 4842} |
| `playwrightWorkerPssKb` | {'int': 4842} |
| `sandHostPssKb` | {'int': 4842} |
| `sessionSyncPssKb` | {'int': 4842} |
| `supervisorPssKb` | {'int': 4842} |
| `uaGovernorPssKb` | {'int': 4842} |
| `unrecognizedNodeProcesses` | {'int': 4842} |
| `unrecognizedNodePssKb` | {'int': 4842} |
| `webBotAuthPssKb` | {'int': 4842} |
| `windowRouterPssKb` | {'int': 4842} |
| `xfcePanelPssKb` | {'int': 4842} |
| `xvfbPssKb` | {'int': 4842} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1088} |
| `kind` | {'str': 1088} |
| `source` | {'str': 1088} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4842 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
