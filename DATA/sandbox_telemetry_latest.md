# sandbox_telemetry_parse — 2026-12-23 01:41:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8087864 lines=17551
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7889 |
| `process_role_sample` | 7889 |
| `store_fuse_start` | 1761 |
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
| `chromeBrowserPssKb` | {'int': 7889} |
| `chromeGpuPssKb` | {'int': 7889} |
| `chromeOtherPssKb` | {'int': 7889} |
| `chromeProcesses` | {'int': 7889} |
| `chromeProfiles` | {'int': 7889} |
| `chromeRendererMaxPssKb` | {'int': 7889} |
| `chromeRendererPssKb` | {'int': 7889} |
| `chromeRenderers` | {'int': 7889} |
| `chromeTabs` | {'int': 7889} |
| `chromeTabsProbedProfiles` | {'int': 7889} |
| `chromeUtilityPssKb` | {'int': 7889} |
| `desktopPssKb` | {'int': 7889} |
| `hostPssKb` | {'int': 7889} |
| `kind` | {'str': 7889} |
| `memAvailableKb` | {'int': 7889} |
| `memTotalKb` | {'int': 7889} |
| `otherPssKb` | {'int': 7889} |
| `processes` | {'int': 7889} |
| `pssFallbackProcesses` | {'int': 7889} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7889} |
| `boundedLogPssKb` | {'int': 7889} |
| `boxNodeOtherPssKb` | {'int': 7889} |
| `cookiePersistPssKb` | {'int': 7889} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7889} |
| `execDaemonWindowProcesses` | {'int': 7889} |
| `execDaemonWindowPssKb` | {'int': 7889} |
| `kind` | {'str': 7889} |
| `playwrightServerPssKb` | {'int': 7889} |
| `playwrightWorkerPssKb` | {'int': 7889} |
| `sandHostPssKb` | {'int': 7889} |
| `sessionSyncPssKb` | {'int': 7889} |
| `supervisorPssKb` | {'int': 7889} |
| `uaGovernorPssKb` | {'int': 7889} |
| `unrecognizedNodeProcesses` | {'int': 7889} |
| `unrecognizedNodePssKb` | {'int': 7889} |
| `webBotAuthPssKb` | {'int': 7889} |
| `windowRouterPssKb` | {'int': 7889} |
| `xfcePanelPssKb` | {'int': 7889} |
| `xvfbPssKb` | {'int': 7889} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1761} |
| `kind` | {'str': 1761} |
| `source` | {'str': 1761} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7889 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
