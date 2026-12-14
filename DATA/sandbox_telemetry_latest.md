# sandbox_telemetry_parse — 2026-12-14 17:52:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1796018 lines=3960
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1754 |
| `process_role_sample` | 1754 |
| `store_fuse_start` | 444 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1754} |
| `chromeGpuPssKb` | {'int': 1754} |
| `chromeOtherPssKb` | {'int': 1754} |
| `chromeProcesses` | {'int': 1754} |
| `chromeProfiles` | {'int': 1754} |
| `chromeRendererMaxPssKb` | {'int': 1754} |
| `chromeRendererPssKb` | {'int': 1754} |
| `chromeRenderers` | {'int': 1754} |
| `chromeTabs` | {'int': 1754} |
| `chromeTabsProbedProfiles` | {'int': 1754} |
| `chromeUtilityPssKb` | {'int': 1754} |
| `desktopPssKb` | {'int': 1754} |
| `hostPssKb` | {'int': 1754} |
| `kind` | {'str': 1754} |
| `memAvailableKb` | {'int': 1754} |
| `memTotalKb` | {'int': 1754} |
| `otherPssKb` | {'int': 1754} |
| `processes` | {'int': 1754} |
| `pssFallbackProcesses` | {'int': 1754} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1754} |
| `boundedLogPssKb` | {'int': 1754} |
| `boxNodeOtherPssKb` | {'int': 1754} |
| `cookiePersistPssKb` | {'int': 1754} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1754} |
| `execDaemonWindowProcesses` | {'int': 1754} |
| `execDaemonWindowPssKb` | {'int': 1754} |
| `kind` | {'str': 1754} |
| `playwrightServerPssKb` | {'int': 1754} |
| `playwrightWorkerPssKb` | {'int': 1754} |
| `sandHostPssKb` | {'int': 1754} |
| `sessionSyncPssKb` | {'int': 1754} |
| `supervisorPssKb` | {'int': 1754} |
| `uaGovernorPssKb` | {'int': 1754} |
| `unrecognizedNodeProcesses` | {'int': 1754} |
| `unrecognizedNodePssKb` | {'int': 1754} |
| `webBotAuthPssKb` | {'int': 1754} |
| `windowRouterPssKb` | {'int': 1754} |
| `xfcePanelPssKb` | {'int': 1754} |
| `xvfbPssKb` | {'int': 1754} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 444} |
| `kind` | {'str': 444} |
| `source` | {'str': 444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1754 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
