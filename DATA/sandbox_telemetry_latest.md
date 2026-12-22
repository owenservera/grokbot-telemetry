# sandbox_telemetry_parse — 2026-12-22 17:13:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7743880 lines=16800
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7555 |
| `process_role_sample` | 7555 |
| `store_fuse_start` | 1678 |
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
| `chromeBrowserPssKb` | {'int': 7555} |
| `chromeGpuPssKb` | {'int': 7555} |
| `chromeOtherPssKb` | {'int': 7555} |
| `chromeProcesses` | {'int': 7555} |
| `chromeProfiles` | {'int': 7555} |
| `chromeRendererMaxPssKb` | {'int': 7555} |
| `chromeRendererPssKb` | {'int': 7555} |
| `chromeRenderers` | {'int': 7555} |
| `chromeTabs` | {'int': 7555} |
| `chromeTabsProbedProfiles` | {'int': 7555} |
| `chromeUtilityPssKb` | {'int': 7555} |
| `desktopPssKb` | {'int': 7555} |
| `hostPssKb` | {'int': 7555} |
| `kind` | {'str': 7555} |
| `memAvailableKb` | {'int': 7555} |
| `memTotalKb` | {'int': 7555} |
| `otherPssKb` | {'int': 7555} |
| `processes` | {'int': 7555} |
| `pssFallbackProcesses` | {'int': 7555} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7555} |
| `boundedLogPssKb` | {'int': 7555} |
| `boxNodeOtherPssKb` | {'int': 7555} |
| `cookiePersistPssKb` | {'int': 7555} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7555} |
| `execDaemonWindowProcesses` | {'int': 7555} |
| `execDaemonWindowPssKb` | {'int': 7555} |
| `kind` | {'str': 7555} |
| `playwrightServerPssKb` | {'int': 7555} |
| `playwrightWorkerPssKb` | {'int': 7555} |
| `sandHostPssKb` | {'int': 7555} |
| `sessionSyncPssKb` | {'int': 7555} |
| `supervisorPssKb` | {'int': 7555} |
| `uaGovernorPssKb` | {'int': 7555} |
| `unrecognizedNodeProcesses` | {'int': 7555} |
| `unrecognizedNodePssKb` | {'int': 7555} |
| `webBotAuthPssKb` | {'int': 7555} |
| `windowRouterPssKb` | {'int': 7555} |
| `xfcePanelPssKb` | {'int': 7555} |
| `xvfbPssKb` | {'int': 7555} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1678} |
| `kind` | {'str': 1678} |
| `source` | {'str': 1678} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7555 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
