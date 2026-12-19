# sandbox_telemetry_parse — 2026-12-19 02:34:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6386516 lines=13856
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6230 |
| `process_role_sample` | 6230 |
| `store_fuse_start` | 1386 |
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
| `chromeBrowserPssKb` | {'int': 6230} |
| `chromeGpuPssKb` | {'int': 6230} |
| `chromeOtherPssKb` | {'int': 6230} |
| `chromeProcesses` | {'int': 6230} |
| `chromeProfiles` | {'int': 6230} |
| `chromeRendererMaxPssKb` | {'int': 6230} |
| `chromeRendererPssKb` | {'int': 6230} |
| `chromeRenderers` | {'int': 6230} |
| `chromeTabs` | {'int': 6230} |
| `chromeTabsProbedProfiles` | {'int': 6230} |
| `chromeUtilityPssKb` | {'int': 6230} |
| `desktopPssKb` | {'int': 6230} |
| `hostPssKb` | {'int': 6230} |
| `kind` | {'str': 6230} |
| `memAvailableKb` | {'int': 6230} |
| `memTotalKb` | {'int': 6230} |
| `otherPssKb` | {'int': 6230} |
| `processes` | {'int': 6230} |
| `pssFallbackProcesses` | {'int': 6230} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6230} |
| `boundedLogPssKb` | {'int': 6230} |
| `boxNodeOtherPssKb` | {'int': 6230} |
| `cookiePersistPssKb` | {'int': 6230} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6230} |
| `execDaemonWindowProcesses` | {'int': 6230} |
| `execDaemonWindowPssKb` | {'int': 6230} |
| `kind` | {'str': 6230} |
| `playwrightServerPssKb` | {'int': 6230} |
| `playwrightWorkerPssKb` | {'int': 6230} |
| `sandHostPssKb` | {'int': 6230} |
| `sessionSyncPssKb` | {'int': 6230} |
| `supervisorPssKb` | {'int': 6230} |
| `uaGovernorPssKb` | {'int': 6230} |
| `unrecognizedNodeProcesses` | {'int': 6230} |
| `unrecognizedNodePssKb` | {'int': 6230} |
| `webBotAuthPssKb` | {'int': 6230} |
| `windowRouterPssKb` | {'int': 6230} |
| `xfcePanelPssKb` | {'int': 6230} |
| `xvfbPssKb` | {'int': 6230} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1386} |
| `kind` | {'str': 1386} |
| `source` | {'str': 1386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6230 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
