# sandbox_telemetry_parse — 2026-12-23 03:14:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8148568 lines=17683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7948 |
| `process_role_sample` | 7948 |
| `store_fuse_start` | 1775 |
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
| `chromeBrowserPssKb` | {'int': 7948} |
| `chromeGpuPssKb` | {'int': 7948} |
| `chromeOtherPssKb` | {'int': 7948} |
| `chromeProcesses` | {'int': 7948} |
| `chromeProfiles` | {'int': 7948} |
| `chromeRendererMaxPssKb` | {'int': 7948} |
| `chromeRendererPssKb` | {'int': 7948} |
| `chromeRenderers` | {'int': 7948} |
| `chromeTabs` | {'int': 7948} |
| `chromeTabsProbedProfiles` | {'int': 7948} |
| `chromeUtilityPssKb` | {'int': 7948} |
| `desktopPssKb` | {'int': 7948} |
| `hostPssKb` | {'int': 7948} |
| `kind` | {'str': 7948} |
| `memAvailableKb` | {'int': 7948} |
| `memTotalKb` | {'int': 7948} |
| `otherPssKb` | {'int': 7948} |
| `processes` | {'int': 7948} |
| `pssFallbackProcesses` | {'int': 7948} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7948} |
| `boundedLogPssKb` | {'int': 7948} |
| `boxNodeOtherPssKb` | {'int': 7948} |
| `cookiePersistPssKb` | {'int': 7948} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7948} |
| `execDaemonWindowProcesses` | {'int': 7948} |
| `execDaemonWindowPssKb` | {'int': 7948} |
| `kind` | {'str': 7948} |
| `playwrightServerPssKb` | {'int': 7948} |
| `playwrightWorkerPssKb` | {'int': 7948} |
| `sandHostPssKb` | {'int': 7948} |
| `sessionSyncPssKb` | {'int': 7948} |
| `supervisorPssKb` | {'int': 7948} |
| `uaGovernorPssKb` | {'int': 7948} |
| `unrecognizedNodeProcesses` | {'int': 7948} |
| `unrecognizedNodePssKb` | {'int': 7948} |
| `webBotAuthPssKb` | {'int': 7948} |
| `windowRouterPssKb` | {'int': 7948} |
| `xfcePanelPssKb` | {'int': 7948} |
| `xvfbPssKb` | {'int': 7948} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7948 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
