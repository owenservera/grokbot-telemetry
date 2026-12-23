# sandbox_telemetry_parse — 2026-12-23 04:05:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8185355 lines=17760
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7984 |
| `process_role_sample` | 7984 |
| `store_fuse_start` | 1780 |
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
| `chromeBrowserPssKb` | {'int': 7984} |
| `chromeGpuPssKb` | {'int': 7984} |
| `chromeOtherPssKb` | {'int': 7984} |
| `chromeProcesses` | {'int': 7984} |
| `chromeProfiles` | {'int': 7984} |
| `chromeRendererMaxPssKb` | {'int': 7984} |
| `chromeRendererPssKb` | {'int': 7984} |
| `chromeRenderers` | {'int': 7984} |
| `chromeTabs` | {'int': 7984} |
| `chromeTabsProbedProfiles` | {'int': 7984} |
| `chromeUtilityPssKb` | {'int': 7984} |
| `desktopPssKb` | {'int': 7984} |
| `hostPssKb` | {'int': 7984} |
| `kind` | {'str': 7984} |
| `memAvailableKb` | {'int': 7984} |
| `memTotalKb` | {'int': 7984} |
| `otherPssKb` | {'int': 7984} |
| `processes` | {'int': 7984} |
| `pssFallbackProcesses` | {'int': 7984} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7984} |
| `boundedLogPssKb` | {'int': 7984} |
| `boxNodeOtherPssKb` | {'int': 7984} |
| `cookiePersistPssKb` | {'int': 7984} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7984} |
| `execDaemonWindowProcesses` | {'int': 7984} |
| `execDaemonWindowPssKb` | {'int': 7984} |
| `kind` | {'str': 7984} |
| `playwrightServerPssKb` | {'int': 7984} |
| `playwrightWorkerPssKb` | {'int': 7984} |
| `sandHostPssKb` | {'int': 7984} |
| `sessionSyncPssKb` | {'int': 7984} |
| `supervisorPssKb` | {'int': 7984} |
| `uaGovernorPssKb` | {'int': 7984} |
| `unrecognizedNodeProcesses` | {'int': 7984} |
| `unrecognizedNodePssKb` | {'int': 7984} |
| `webBotAuthPssKb` | {'int': 7984} |
| `windowRouterPssKb` | {'int': 7984} |
| `xfcePanelPssKb` | {'int': 7984} |
| `xvfbPssKb` | {'int': 7984} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1780} |
| `kind` | {'str': 1780} |
| `source` | {'str': 1780} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7984 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
