# sandbox_telemetry_parse — 2026-12-19 01:14:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6319531 lines=13716
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6164 |
| `process_role_sample` | 6164 |
| `store_fuse_start` | 1378 |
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
| `chromeBrowserPssKb` | {'int': 6164} |
| `chromeGpuPssKb` | {'int': 6164} |
| `chromeOtherPssKb` | {'int': 6164} |
| `chromeProcesses` | {'int': 6164} |
| `chromeProfiles` | {'int': 6164} |
| `chromeRendererMaxPssKb` | {'int': 6164} |
| `chromeRendererPssKb` | {'int': 6164} |
| `chromeRenderers` | {'int': 6164} |
| `chromeTabs` | {'int': 6164} |
| `chromeTabsProbedProfiles` | {'int': 6164} |
| `chromeUtilityPssKb` | {'int': 6164} |
| `desktopPssKb` | {'int': 6164} |
| `hostPssKb` | {'int': 6164} |
| `kind` | {'str': 6164} |
| `memAvailableKb` | {'int': 6164} |
| `memTotalKb` | {'int': 6164} |
| `otherPssKb` | {'int': 6164} |
| `processes` | {'int': 6164} |
| `pssFallbackProcesses` | {'int': 6164} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6164} |
| `boundedLogPssKb` | {'int': 6164} |
| `boxNodeOtherPssKb` | {'int': 6164} |
| `cookiePersistPssKb` | {'int': 6164} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6164} |
| `execDaemonWindowProcesses` | {'int': 6164} |
| `execDaemonWindowPssKb` | {'int': 6164} |
| `kind` | {'str': 6164} |
| `playwrightServerPssKb` | {'int': 6164} |
| `playwrightWorkerPssKb` | {'int': 6164} |
| `sandHostPssKb` | {'int': 6164} |
| `sessionSyncPssKb` | {'int': 6164} |
| `supervisorPssKb` | {'int': 6164} |
| `uaGovernorPssKb` | {'int': 6164} |
| `unrecognizedNodeProcesses` | {'int': 6164} |
| `unrecognizedNodePssKb` | {'int': 6164} |
| `webBotAuthPssKb` | {'int': 6164} |
| `windowRouterPssKb` | {'int': 6164} |
| `xfcePanelPssKb` | {'int': 6164} |
| `xvfbPssKb` | {'int': 6164} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1378} |
| `kind` | {'str': 1378} |
| `source` | {'str': 1378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6164 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
