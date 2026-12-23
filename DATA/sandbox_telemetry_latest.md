# sandbox_telemetry_parse — 2026-12-23 06:49:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8314994 lines=18030
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8111 |
| `process_role_sample` | 8111 |
| `store_fuse_start` | 1796 |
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
| `chromeBrowserPssKb` | {'int': 8111} |
| `chromeGpuPssKb` | {'int': 8111} |
| `chromeOtherPssKb` | {'int': 8111} |
| `chromeProcesses` | {'int': 8111} |
| `chromeProfiles` | {'int': 8111} |
| `chromeRendererMaxPssKb` | {'int': 8111} |
| `chromeRendererPssKb` | {'int': 8111} |
| `chromeRenderers` | {'int': 8111} |
| `chromeTabs` | {'int': 8111} |
| `chromeTabsProbedProfiles` | {'int': 8111} |
| `chromeUtilityPssKb` | {'int': 8111} |
| `desktopPssKb` | {'int': 8111} |
| `hostPssKb` | {'int': 8111} |
| `kind` | {'str': 8111} |
| `memAvailableKb` | {'int': 8111} |
| `memTotalKb` | {'int': 8111} |
| `otherPssKb` | {'int': 8111} |
| `processes` | {'int': 8111} |
| `pssFallbackProcesses` | {'int': 8111} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8111} |
| `boundedLogPssKb` | {'int': 8111} |
| `boxNodeOtherPssKb` | {'int': 8111} |
| `cookiePersistPssKb` | {'int': 8111} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8111} |
| `execDaemonWindowProcesses` | {'int': 8111} |
| `execDaemonWindowPssKb` | {'int': 8111} |
| `kind` | {'str': 8111} |
| `playwrightServerPssKb` | {'int': 8111} |
| `playwrightWorkerPssKb` | {'int': 8111} |
| `sandHostPssKb` | {'int': 8111} |
| `sessionSyncPssKb` | {'int': 8111} |
| `supervisorPssKb` | {'int': 8111} |
| `uaGovernorPssKb` | {'int': 8111} |
| `unrecognizedNodeProcesses` | {'int': 8111} |
| `unrecognizedNodePssKb` | {'int': 8111} |
| `webBotAuthPssKb` | {'int': 8111} |
| `windowRouterPssKb` | {'int': 8111} |
| `xfcePanelPssKb` | {'int': 8111} |
| `xvfbPssKb` | {'int': 8111} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1796} |
| `kind` | {'str': 1796} |
| `source` | {'str': 1796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8111 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
