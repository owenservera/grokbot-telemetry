# sandbox_telemetry_parse — 2026-12-16 12:11:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3608755 lines=7885
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3518 |
| `process_role_sample` | 3518 |
| `store_fuse_start` | 839 |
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
| `chromeBrowserPssKb` | {'int': 3518} |
| `chromeGpuPssKb` | {'int': 3518} |
| `chromeOtherPssKb` | {'int': 3518} |
| `chromeProcesses` | {'int': 3518} |
| `chromeProfiles` | {'int': 3518} |
| `chromeRendererMaxPssKb` | {'int': 3518} |
| `chromeRendererPssKb` | {'int': 3518} |
| `chromeRenderers` | {'int': 3518} |
| `chromeTabs` | {'int': 3518} |
| `chromeTabsProbedProfiles` | {'int': 3518} |
| `chromeUtilityPssKb` | {'int': 3518} |
| `desktopPssKb` | {'int': 3518} |
| `hostPssKb` | {'int': 3518} |
| `kind` | {'str': 3518} |
| `memAvailableKb` | {'int': 3518} |
| `memTotalKb` | {'int': 3518} |
| `otherPssKb` | {'int': 3518} |
| `processes` | {'int': 3518} |
| `pssFallbackProcesses` | {'int': 3518} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3518} |
| `boundedLogPssKb` | {'int': 3518} |
| `boxNodeOtherPssKb` | {'int': 3518} |
| `cookiePersistPssKb` | {'int': 3518} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3518} |
| `execDaemonWindowProcesses` | {'int': 3518} |
| `execDaemonWindowPssKb` | {'int': 3518} |
| `kind` | {'str': 3518} |
| `playwrightServerPssKb` | {'int': 3518} |
| `playwrightWorkerPssKb` | {'int': 3518} |
| `sandHostPssKb` | {'int': 3518} |
| `sessionSyncPssKb` | {'int': 3518} |
| `supervisorPssKb` | {'int': 3518} |
| `uaGovernorPssKb` | {'int': 3518} |
| `unrecognizedNodeProcesses` | {'int': 3518} |
| `unrecognizedNodePssKb` | {'int': 3518} |
| `webBotAuthPssKb` | {'int': 3518} |
| `windowRouterPssKb` | {'int': 3518} |
| `xfcePanelPssKb` | {'int': 3518} |
| `xvfbPssKb` | {'int': 3518} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 839} |
| `kind` | {'str': 839} |
| `source` | {'str': 839} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3518 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
