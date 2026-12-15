# sandbox_telemetry_parse — 2026-12-15 23:06:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3052625 lines=6683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2977 |
| `process_role_sample` | 2977 |
| `store_fuse_start` | 719 |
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
| `chromeBrowserPssKb` | {'int': 2977} |
| `chromeGpuPssKb` | {'int': 2977} |
| `chromeOtherPssKb` | {'int': 2977} |
| `chromeProcesses` | {'int': 2977} |
| `chromeProfiles` | {'int': 2977} |
| `chromeRendererMaxPssKb` | {'int': 2977} |
| `chromeRendererPssKb` | {'int': 2977} |
| `chromeRenderers` | {'int': 2977} |
| `chromeTabs` | {'int': 2977} |
| `chromeTabsProbedProfiles` | {'int': 2977} |
| `chromeUtilityPssKb` | {'int': 2977} |
| `desktopPssKb` | {'int': 2977} |
| `hostPssKb` | {'int': 2977} |
| `kind` | {'str': 2977} |
| `memAvailableKb` | {'int': 2977} |
| `memTotalKb` | {'int': 2977} |
| `otherPssKb` | {'int': 2977} |
| `processes` | {'int': 2977} |
| `pssFallbackProcesses` | {'int': 2977} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2977} |
| `boundedLogPssKb` | {'int': 2977} |
| `boxNodeOtherPssKb` | {'int': 2977} |
| `cookiePersistPssKb` | {'int': 2977} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2977} |
| `execDaemonWindowProcesses` | {'int': 2977} |
| `execDaemonWindowPssKb` | {'int': 2977} |
| `kind` | {'str': 2977} |
| `playwrightServerPssKb` | {'int': 2977} |
| `playwrightWorkerPssKb` | {'int': 2977} |
| `sandHostPssKb` | {'int': 2977} |
| `sessionSyncPssKb` | {'int': 2977} |
| `supervisorPssKb` | {'int': 2977} |
| `uaGovernorPssKb` | {'int': 2977} |
| `unrecognizedNodeProcesses` | {'int': 2977} |
| `unrecognizedNodePssKb` | {'int': 2977} |
| `webBotAuthPssKb` | {'int': 2977} |
| `windowRouterPssKb` | {'int': 2977} |
| `xfcePanelPssKb` | {'int': 2977} |
| `xvfbPssKb` | {'int': 2977} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 719} |
| `kind` | {'str': 719} |
| `source` | {'str': 719} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2977 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
