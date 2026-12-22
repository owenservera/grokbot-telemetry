# sandbox_telemetry_parse — 2026-12-22 20:24:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7880501 lines=17094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7688 |
| `process_role_sample` | 7688 |
| `store_fuse_start` | 1706 |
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
| `chromeBrowserPssKb` | {'int': 7688} |
| `chromeGpuPssKb` | {'int': 7688} |
| `chromeOtherPssKb` | {'int': 7688} |
| `chromeProcesses` | {'int': 7688} |
| `chromeProfiles` | {'int': 7688} |
| `chromeRendererMaxPssKb` | {'int': 7688} |
| `chromeRendererPssKb` | {'int': 7688} |
| `chromeRenderers` | {'int': 7688} |
| `chromeTabs` | {'int': 7688} |
| `chromeTabsProbedProfiles` | {'int': 7688} |
| `chromeUtilityPssKb` | {'int': 7688} |
| `desktopPssKb` | {'int': 7688} |
| `hostPssKb` | {'int': 7688} |
| `kind` | {'str': 7688} |
| `memAvailableKb` | {'int': 7688} |
| `memTotalKb` | {'int': 7688} |
| `otherPssKb` | {'int': 7688} |
| `processes` | {'int': 7688} |
| `pssFallbackProcesses` | {'int': 7688} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7688} |
| `boundedLogPssKb` | {'int': 7688} |
| `boxNodeOtherPssKb` | {'int': 7688} |
| `cookiePersistPssKb` | {'int': 7688} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7688} |
| `execDaemonWindowProcesses` | {'int': 7688} |
| `execDaemonWindowPssKb` | {'int': 7688} |
| `kind` | {'str': 7688} |
| `playwrightServerPssKb` | {'int': 7688} |
| `playwrightWorkerPssKb` | {'int': 7688} |
| `sandHostPssKb` | {'int': 7688} |
| `sessionSyncPssKb` | {'int': 7688} |
| `supervisorPssKb` | {'int': 7688} |
| `uaGovernorPssKb` | {'int': 7688} |
| `unrecognizedNodeProcesses` | {'int': 7688} |
| `unrecognizedNodePssKb` | {'int': 7688} |
| `webBotAuthPssKb` | {'int': 7688} |
| `windowRouterPssKb` | {'int': 7688} |
| `xfcePanelPssKb` | {'int': 7688} |
| `xvfbPssKb` | {'int': 7688} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1706} |
| `kind` | {'str': 1706} |
| `source` | {'str': 1706} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7688 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
