# sandbox_telemetry_parse — 2026-12-17 17:17:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4957027 lines=10762
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4833 |
| `process_role_sample` | 4833 |
| `store_fuse_start` | 1086 |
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
| `chromeBrowserPssKb` | {'int': 4833} |
| `chromeGpuPssKb` | {'int': 4833} |
| `chromeOtherPssKb` | {'int': 4833} |
| `chromeProcesses` | {'int': 4833} |
| `chromeProfiles` | {'int': 4833} |
| `chromeRendererMaxPssKb` | {'int': 4833} |
| `chromeRendererPssKb` | {'int': 4833} |
| `chromeRenderers` | {'int': 4833} |
| `chromeTabs` | {'int': 4833} |
| `chromeTabsProbedProfiles` | {'int': 4833} |
| `chromeUtilityPssKb` | {'int': 4833} |
| `desktopPssKb` | {'int': 4833} |
| `hostPssKb` | {'int': 4833} |
| `kind` | {'str': 4833} |
| `memAvailableKb` | {'int': 4833} |
| `memTotalKb` | {'int': 4833} |
| `otherPssKb` | {'int': 4833} |
| `processes` | {'int': 4833} |
| `pssFallbackProcesses` | {'int': 4833} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4833} |
| `boundedLogPssKb` | {'int': 4833} |
| `boxNodeOtherPssKb` | {'int': 4833} |
| `cookiePersistPssKb` | {'int': 4833} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4833} |
| `execDaemonWindowProcesses` | {'int': 4833} |
| `execDaemonWindowPssKb` | {'int': 4833} |
| `kind` | {'str': 4833} |
| `playwrightServerPssKb` | {'int': 4833} |
| `playwrightWorkerPssKb` | {'int': 4833} |
| `sandHostPssKb` | {'int': 4833} |
| `sessionSyncPssKb` | {'int': 4833} |
| `supervisorPssKb` | {'int': 4833} |
| `uaGovernorPssKb` | {'int': 4833} |
| `unrecognizedNodeProcesses` | {'int': 4833} |
| `unrecognizedNodePssKb` | {'int': 4833} |
| `webBotAuthPssKb` | {'int': 4833} |
| `windowRouterPssKb` | {'int': 4833} |
| `xfcePanelPssKb` | {'int': 4833} |
| `xvfbPssKb` | {'int': 4833} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1086} |
| `kind` | {'str': 1086} |
| `source` | {'str': 1086} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4833 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
