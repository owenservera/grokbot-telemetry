# sandbox_telemetry_parse — 2026-12-15 18:06:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2827144 lines=6203
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2757 |
| `process_role_sample` | 2757 |
| `store_fuse_start` | 679 |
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
| `chromeBrowserPssKb` | {'int': 2757} |
| `chromeGpuPssKb` | {'int': 2757} |
| `chromeOtherPssKb` | {'int': 2757} |
| `chromeProcesses` | {'int': 2757} |
| `chromeProfiles` | {'int': 2757} |
| `chromeRendererMaxPssKb` | {'int': 2757} |
| `chromeRendererPssKb` | {'int': 2757} |
| `chromeRenderers` | {'int': 2757} |
| `chromeTabs` | {'int': 2757} |
| `chromeTabsProbedProfiles` | {'int': 2757} |
| `chromeUtilityPssKb` | {'int': 2757} |
| `desktopPssKb` | {'int': 2757} |
| `hostPssKb` | {'int': 2757} |
| `kind` | {'str': 2757} |
| `memAvailableKb` | {'int': 2757} |
| `memTotalKb` | {'int': 2757} |
| `otherPssKb` | {'int': 2757} |
| `processes` | {'int': 2757} |
| `pssFallbackProcesses` | {'int': 2757} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2757} |
| `boundedLogPssKb` | {'int': 2757} |
| `boxNodeOtherPssKb` | {'int': 2757} |
| `cookiePersistPssKb` | {'int': 2757} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2757} |
| `execDaemonWindowProcesses` | {'int': 2757} |
| `execDaemonWindowPssKb` | {'int': 2757} |
| `kind` | {'str': 2757} |
| `playwrightServerPssKb` | {'int': 2757} |
| `playwrightWorkerPssKb` | {'int': 2757} |
| `sandHostPssKb` | {'int': 2757} |
| `sessionSyncPssKb` | {'int': 2757} |
| `supervisorPssKb` | {'int': 2757} |
| `uaGovernorPssKb` | {'int': 2757} |
| `unrecognizedNodeProcesses` | {'int': 2757} |
| `unrecognizedNodePssKb` | {'int': 2757} |
| `webBotAuthPssKb` | {'int': 2757} |
| `windowRouterPssKb` | {'int': 2757} |
| `xfcePanelPssKb` | {'int': 2757} |
| `xvfbPssKb` | {'int': 2757} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 679} |
| `kind` | {'str': 679} |
| `source` | {'str': 679} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2757 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
