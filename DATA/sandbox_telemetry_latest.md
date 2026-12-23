# sandbox_telemetry_parse — 2026-12-23 07:55:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8374109 lines=18152
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8169 |
| `process_role_sample` | 8169 |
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
| `chromeBrowserPssKb` | {'int': 8169} |
| `chromeGpuPssKb` | {'int': 8169} |
| `chromeOtherPssKb` | {'int': 8169} |
| `chromeProcesses` | {'int': 8169} |
| `chromeProfiles` | {'int': 8169} |
| `chromeRendererMaxPssKb` | {'int': 8169} |
| `chromeRendererPssKb` | {'int': 8169} |
| `chromeRenderers` | {'int': 8169} |
| `chromeTabs` | {'int': 8169} |
| `chromeTabsProbedProfiles` | {'int': 8169} |
| `chromeUtilityPssKb` | {'int': 8169} |
| `desktopPssKb` | {'int': 8169} |
| `hostPssKb` | {'int': 8169} |
| `kind` | {'str': 8169} |
| `memAvailableKb` | {'int': 8169} |
| `memTotalKb` | {'int': 8169} |
| `otherPssKb` | {'int': 8169} |
| `processes` | {'int': 8169} |
| `pssFallbackProcesses` | {'int': 8169} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8169} |
| `boundedLogPssKb` | {'int': 8169} |
| `boxNodeOtherPssKb` | {'int': 8169} |
| `cookiePersistPssKb` | {'int': 8169} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8169} |
| `execDaemonWindowProcesses` | {'int': 8169} |
| `execDaemonWindowPssKb` | {'int': 8169} |
| `kind` | {'str': 8169} |
| `playwrightServerPssKb` | {'int': 8169} |
| `playwrightWorkerPssKb` | {'int': 8169} |
| `sandHostPssKb` | {'int': 8169} |
| `sessionSyncPssKb` | {'int': 8169} |
| `supervisorPssKb` | {'int': 8169} |
| `uaGovernorPssKb` | {'int': 8169} |
| `unrecognizedNodeProcesses` | {'int': 8169} |
| `unrecognizedNodePssKb` | {'int': 8169} |
| `webBotAuthPssKb` | {'int': 8169} |
| `windowRouterPssKb` | {'int': 8169} |
| `xfcePanelPssKb` | {'int': 8169} |
| `xvfbPssKb` | {'int': 8169} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8169 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
