# sandbox_telemetry_parse — 2026-12-16 11:28:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3578889 lines=7820
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3489 |
| `process_role_sample` | 3489 |
| `store_fuse_start` | 832 |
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
| `chromeBrowserPssKb` | {'int': 3489} |
| `chromeGpuPssKb` | {'int': 3489} |
| `chromeOtherPssKb` | {'int': 3489} |
| `chromeProcesses` | {'int': 3489} |
| `chromeProfiles` | {'int': 3489} |
| `chromeRendererMaxPssKb` | {'int': 3489} |
| `chromeRendererPssKb` | {'int': 3489} |
| `chromeRenderers` | {'int': 3489} |
| `chromeTabs` | {'int': 3489} |
| `chromeTabsProbedProfiles` | {'int': 3489} |
| `chromeUtilityPssKb` | {'int': 3489} |
| `desktopPssKb` | {'int': 3489} |
| `hostPssKb` | {'int': 3489} |
| `kind` | {'str': 3489} |
| `memAvailableKb` | {'int': 3489} |
| `memTotalKb` | {'int': 3489} |
| `otherPssKb` | {'int': 3489} |
| `processes` | {'int': 3489} |
| `pssFallbackProcesses` | {'int': 3489} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3489} |
| `boundedLogPssKb` | {'int': 3489} |
| `boxNodeOtherPssKb` | {'int': 3489} |
| `cookiePersistPssKb` | {'int': 3489} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3489} |
| `execDaemonWindowProcesses` | {'int': 3489} |
| `execDaemonWindowPssKb` | {'int': 3489} |
| `kind` | {'str': 3489} |
| `playwrightServerPssKb` | {'int': 3489} |
| `playwrightWorkerPssKb` | {'int': 3489} |
| `sandHostPssKb` | {'int': 3489} |
| `sessionSyncPssKb` | {'int': 3489} |
| `supervisorPssKb` | {'int': 3489} |
| `uaGovernorPssKb` | {'int': 3489} |
| `unrecognizedNodeProcesses` | {'int': 3489} |
| `unrecognizedNodePssKb` | {'int': 3489} |
| `webBotAuthPssKb` | {'int': 3489} |
| `windowRouterPssKb` | {'int': 3489} |
| `xfcePanelPssKb` | {'int': 3489} |
| `xvfbPssKb` | {'int': 3489} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 832} |
| `kind` | {'str': 832} |
| `source` | {'str': 832} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3489 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
