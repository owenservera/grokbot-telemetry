# sandbox_telemetry_parse — 2026-12-22 17:28:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7758115 lines=16829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7569 |
| `process_role_sample` | 7569 |
| `store_fuse_start` | 1679 |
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
| `chromeBrowserPssKb` | {'int': 7569} |
| `chromeGpuPssKb` | {'int': 7569} |
| `chromeOtherPssKb` | {'int': 7569} |
| `chromeProcesses` | {'int': 7569} |
| `chromeProfiles` | {'int': 7569} |
| `chromeRendererMaxPssKb` | {'int': 7569} |
| `chromeRendererPssKb` | {'int': 7569} |
| `chromeRenderers` | {'int': 7569} |
| `chromeTabs` | {'int': 7569} |
| `chromeTabsProbedProfiles` | {'int': 7569} |
| `chromeUtilityPssKb` | {'int': 7569} |
| `desktopPssKb` | {'int': 7569} |
| `hostPssKb` | {'int': 7569} |
| `kind` | {'str': 7569} |
| `memAvailableKb` | {'int': 7569} |
| `memTotalKb` | {'int': 7569} |
| `otherPssKb` | {'int': 7569} |
| `processes` | {'int': 7569} |
| `pssFallbackProcesses` | {'int': 7569} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7569} |
| `boundedLogPssKb` | {'int': 7569} |
| `boxNodeOtherPssKb` | {'int': 7569} |
| `cookiePersistPssKb` | {'int': 7569} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7569} |
| `execDaemonWindowProcesses` | {'int': 7569} |
| `execDaemonWindowPssKb` | {'int': 7569} |
| `kind` | {'str': 7569} |
| `playwrightServerPssKb` | {'int': 7569} |
| `playwrightWorkerPssKb` | {'int': 7569} |
| `sandHostPssKb` | {'int': 7569} |
| `sessionSyncPssKb` | {'int': 7569} |
| `supervisorPssKb` | {'int': 7569} |
| `uaGovernorPssKb` | {'int': 7569} |
| `unrecognizedNodeProcesses` | {'int': 7569} |
| `unrecognizedNodePssKb` | {'int': 7569} |
| `webBotAuthPssKb` | {'int': 7569} |
| `windowRouterPssKb` | {'int': 7569} |
| `xfcePanelPssKb` | {'int': 7569} |
| `xvfbPssKb` | {'int': 7569} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1679} |
| `kind` | {'str': 1679} |
| `source` | {'str': 1679} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7569 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
