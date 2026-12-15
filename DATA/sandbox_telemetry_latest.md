# sandbox_telemetry_parse — 2026-12-15 19:14:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2876513 lines=6310
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2805 |
| `process_role_sample` | 2805 |
| `store_fuse_start` | 690 |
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
| `chromeBrowserPssKb` | {'int': 2805} |
| `chromeGpuPssKb` | {'int': 2805} |
| `chromeOtherPssKb` | {'int': 2805} |
| `chromeProcesses` | {'int': 2805} |
| `chromeProfiles` | {'int': 2805} |
| `chromeRendererMaxPssKb` | {'int': 2805} |
| `chromeRendererPssKb` | {'int': 2805} |
| `chromeRenderers` | {'int': 2805} |
| `chromeTabs` | {'int': 2805} |
| `chromeTabsProbedProfiles` | {'int': 2805} |
| `chromeUtilityPssKb` | {'int': 2805} |
| `desktopPssKb` | {'int': 2805} |
| `hostPssKb` | {'int': 2805} |
| `kind` | {'str': 2805} |
| `memAvailableKb` | {'int': 2805} |
| `memTotalKb` | {'int': 2805} |
| `otherPssKb` | {'int': 2805} |
| `processes` | {'int': 2805} |
| `pssFallbackProcesses` | {'int': 2805} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2805} |
| `boundedLogPssKb` | {'int': 2805} |
| `boxNodeOtherPssKb` | {'int': 2805} |
| `cookiePersistPssKb` | {'int': 2805} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2805} |
| `execDaemonWindowProcesses` | {'int': 2805} |
| `execDaemonWindowPssKb` | {'int': 2805} |
| `kind` | {'str': 2805} |
| `playwrightServerPssKb` | {'int': 2805} |
| `playwrightWorkerPssKb` | {'int': 2805} |
| `sandHostPssKb` | {'int': 2805} |
| `sessionSyncPssKb` | {'int': 2805} |
| `supervisorPssKb` | {'int': 2805} |
| `uaGovernorPssKb` | {'int': 2805} |
| `unrecognizedNodeProcesses` | {'int': 2805} |
| `unrecognizedNodePssKb` | {'int': 2805} |
| `webBotAuthPssKb` | {'int': 2805} |
| `windowRouterPssKb` | {'int': 2805} |
| `xfcePanelPssKb` | {'int': 2805} |
| `xvfbPssKb` | {'int': 2805} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 690} |
| `kind` | {'str': 690} |
| `source` | {'str': 690} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2805 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
