# sandbox_telemetry_parse — 2026-12-18 09:18:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5659433 lines=12277
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5519 |
| `process_role_sample` | 5519 |
| `store_fuse_start` | 1229 |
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
| `chromeBrowserPssKb` | {'int': 5519} |
| `chromeGpuPssKb` | {'int': 5519} |
| `chromeOtherPssKb` | {'int': 5519} |
| `chromeProcesses` | {'int': 5519} |
| `chromeProfiles` | {'int': 5519} |
| `chromeRendererMaxPssKb` | {'int': 5519} |
| `chromeRendererPssKb` | {'int': 5519} |
| `chromeRenderers` | {'int': 5519} |
| `chromeTabs` | {'int': 5519} |
| `chromeTabsProbedProfiles` | {'int': 5519} |
| `chromeUtilityPssKb` | {'int': 5519} |
| `desktopPssKb` | {'int': 5519} |
| `hostPssKb` | {'int': 5519} |
| `kind` | {'str': 5519} |
| `memAvailableKb` | {'int': 5519} |
| `memTotalKb` | {'int': 5519} |
| `otherPssKb` | {'int': 5519} |
| `processes` | {'int': 5519} |
| `pssFallbackProcesses` | {'int': 5519} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5519} |
| `boundedLogPssKb` | {'int': 5519} |
| `boxNodeOtherPssKb` | {'int': 5519} |
| `cookiePersistPssKb` | {'int': 5519} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5519} |
| `execDaemonWindowProcesses` | {'int': 5519} |
| `execDaemonWindowPssKb` | {'int': 5519} |
| `kind` | {'str': 5519} |
| `playwrightServerPssKb` | {'int': 5519} |
| `playwrightWorkerPssKb` | {'int': 5519} |
| `sandHostPssKb` | {'int': 5519} |
| `sessionSyncPssKb` | {'int': 5519} |
| `supervisorPssKb` | {'int': 5519} |
| `uaGovernorPssKb` | {'int': 5519} |
| `unrecognizedNodeProcesses` | {'int': 5519} |
| `unrecognizedNodePssKb` | {'int': 5519} |
| `webBotAuthPssKb` | {'int': 5519} |
| `windowRouterPssKb` | {'int': 5519} |
| `xfcePanelPssKb` | {'int': 5519} |
| `xvfbPssKb` | {'int': 5519} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1229} |
| `kind` | {'str': 1229} |
| `source` | {'str': 1229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5519 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
