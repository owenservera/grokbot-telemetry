# sandbox_telemetry_parse — 2026-12-22 23:04:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7975778 lines=17308
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7780 |
| `process_role_sample` | 7780 |
| `store_fuse_start` | 1736 |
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
| `chromeBrowserPssKb` | {'int': 7780} |
| `chromeGpuPssKb` | {'int': 7780} |
| `chromeOtherPssKb` | {'int': 7780} |
| `chromeProcesses` | {'int': 7780} |
| `chromeProfiles` | {'int': 7780} |
| `chromeRendererMaxPssKb` | {'int': 7780} |
| `chromeRendererPssKb` | {'int': 7780} |
| `chromeRenderers` | {'int': 7780} |
| `chromeTabs` | {'int': 7780} |
| `chromeTabsProbedProfiles` | {'int': 7780} |
| `chromeUtilityPssKb` | {'int': 7780} |
| `desktopPssKb` | {'int': 7780} |
| `hostPssKb` | {'int': 7780} |
| `kind` | {'str': 7780} |
| `memAvailableKb` | {'int': 7780} |
| `memTotalKb` | {'int': 7780} |
| `otherPssKb` | {'int': 7780} |
| `processes` | {'int': 7780} |
| `pssFallbackProcesses` | {'int': 7780} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7780} |
| `boundedLogPssKb` | {'int': 7780} |
| `boxNodeOtherPssKb` | {'int': 7780} |
| `cookiePersistPssKb` | {'int': 7780} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7780} |
| `execDaemonWindowProcesses` | {'int': 7780} |
| `execDaemonWindowPssKb` | {'int': 7780} |
| `kind` | {'str': 7780} |
| `playwrightServerPssKb` | {'int': 7780} |
| `playwrightWorkerPssKb` | {'int': 7780} |
| `sandHostPssKb` | {'int': 7780} |
| `sessionSyncPssKb` | {'int': 7780} |
| `supervisorPssKb` | {'int': 7780} |
| `uaGovernorPssKb` | {'int': 7780} |
| `unrecognizedNodeProcesses` | {'int': 7780} |
| `unrecognizedNodePssKb` | {'int': 7780} |
| `webBotAuthPssKb` | {'int': 7780} |
| `windowRouterPssKb` | {'int': 7780} |
| `xfcePanelPssKb` | {'int': 7780} |
| `xvfbPssKb` | {'int': 7780} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1736} |
| `kind` | {'str': 1736} |
| `source` | {'str': 1736} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7780 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
