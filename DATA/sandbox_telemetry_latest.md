# sandbox_telemetry_parse — 2026-12-22 21:48:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7932185 lines=17209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7738 |
| `process_role_sample` | 7738 |
| `store_fuse_start` | 1721 |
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
| `chromeBrowserPssKb` | {'int': 7738} |
| `chromeGpuPssKb` | {'int': 7738} |
| `chromeOtherPssKb` | {'int': 7738} |
| `chromeProcesses` | {'int': 7738} |
| `chromeProfiles` | {'int': 7738} |
| `chromeRendererMaxPssKb` | {'int': 7738} |
| `chromeRendererPssKb` | {'int': 7738} |
| `chromeRenderers` | {'int': 7738} |
| `chromeTabs` | {'int': 7738} |
| `chromeTabsProbedProfiles` | {'int': 7738} |
| `chromeUtilityPssKb` | {'int': 7738} |
| `desktopPssKb` | {'int': 7738} |
| `hostPssKb` | {'int': 7738} |
| `kind` | {'str': 7738} |
| `memAvailableKb` | {'int': 7738} |
| `memTotalKb` | {'int': 7738} |
| `otherPssKb` | {'int': 7738} |
| `processes` | {'int': 7738} |
| `pssFallbackProcesses` | {'int': 7738} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7738} |
| `boundedLogPssKb` | {'int': 7738} |
| `boxNodeOtherPssKb` | {'int': 7738} |
| `cookiePersistPssKb` | {'int': 7738} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7738} |
| `execDaemonWindowProcesses` | {'int': 7738} |
| `execDaemonWindowPssKb` | {'int': 7738} |
| `kind` | {'str': 7738} |
| `playwrightServerPssKb` | {'int': 7738} |
| `playwrightWorkerPssKb` | {'int': 7738} |
| `sandHostPssKb` | {'int': 7738} |
| `sessionSyncPssKb` | {'int': 7738} |
| `supervisorPssKb` | {'int': 7738} |
| `uaGovernorPssKb` | {'int': 7738} |
| `unrecognizedNodeProcesses` | {'int': 7738} |
| `unrecognizedNodePssKb` | {'int': 7738} |
| `webBotAuthPssKb` | {'int': 7738} |
| `windowRouterPssKb` | {'int': 7738} |
| `xfcePanelPssKb` | {'int': 7738} |
| `xvfbPssKb` | {'int': 7738} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1721} |
| `kind` | {'str': 1721} |
| `source` | {'str': 1721} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7738 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
