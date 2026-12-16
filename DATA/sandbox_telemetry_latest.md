# sandbox_telemetry_parse — 2026-12-16 01:42:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3164868 lines=6928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3086 |
| `process_role_sample` | 3086 |
| `store_fuse_start` | 746 |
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
| `chromeBrowserPssKb` | {'int': 3086} |
| `chromeGpuPssKb` | {'int': 3086} |
| `chromeOtherPssKb` | {'int': 3086} |
| `chromeProcesses` | {'int': 3086} |
| `chromeProfiles` | {'int': 3086} |
| `chromeRendererMaxPssKb` | {'int': 3086} |
| `chromeRendererPssKb` | {'int': 3086} |
| `chromeRenderers` | {'int': 3086} |
| `chromeTabs` | {'int': 3086} |
| `chromeTabsProbedProfiles` | {'int': 3086} |
| `chromeUtilityPssKb` | {'int': 3086} |
| `desktopPssKb` | {'int': 3086} |
| `hostPssKb` | {'int': 3086} |
| `kind` | {'str': 3086} |
| `memAvailableKb` | {'int': 3086} |
| `memTotalKb` | {'int': 3086} |
| `otherPssKb` | {'int': 3086} |
| `processes` | {'int': 3086} |
| `pssFallbackProcesses` | {'int': 3086} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3086} |
| `boundedLogPssKb` | {'int': 3086} |
| `boxNodeOtherPssKb` | {'int': 3086} |
| `cookiePersistPssKb` | {'int': 3086} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3086} |
| `execDaemonWindowProcesses` | {'int': 3086} |
| `execDaemonWindowPssKb` | {'int': 3086} |
| `kind` | {'str': 3086} |
| `playwrightServerPssKb` | {'int': 3086} |
| `playwrightWorkerPssKb` | {'int': 3086} |
| `sandHostPssKb` | {'int': 3086} |
| `sessionSyncPssKb` | {'int': 3086} |
| `supervisorPssKb` | {'int': 3086} |
| `uaGovernorPssKb` | {'int': 3086} |
| `unrecognizedNodeProcesses` | {'int': 3086} |
| `unrecognizedNodePssKb` | {'int': 3086} |
| `webBotAuthPssKb` | {'int': 3086} |
| `windowRouterPssKb` | {'int': 3086} |
| `xfcePanelPssKb` | {'int': 3086} |
| `xvfbPssKb` | {'int': 3086} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 746} |
| `kind` | {'str': 746} |
| `source` | {'str': 746} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3086 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
