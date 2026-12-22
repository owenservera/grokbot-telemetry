# sandbox_telemetry_parse — 2026-12-22 08:53:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7413466 lines=16080
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7234 |
| `process_role_sample` | 7234 |
| `store_fuse_start` | 1600 |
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
| `chromeBrowserPssKb` | {'int': 7234} |
| `chromeGpuPssKb` | {'int': 7234} |
| `chromeOtherPssKb` | {'int': 7234} |
| `chromeProcesses` | {'int': 7234} |
| `chromeProfiles` | {'int': 7234} |
| `chromeRendererMaxPssKb` | {'int': 7234} |
| `chromeRendererPssKb` | {'int': 7234} |
| `chromeRenderers` | {'int': 7234} |
| `chromeTabs` | {'int': 7234} |
| `chromeTabsProbedProfiles` | {'int': 7234} |
| `chromeUtilityPssKb` | {'int': 7234} |
| `desktopPssKb` | {'int': 7234} |
| `hostPssKb` | {'int': 7234} |
| `kind` | {'str': 7234} |
| `memAvailableKb` | {'int': 7234} |
| `memTotalKb` | {'int': 7234} |
| `otherPssKb` | {'int': 7234} |
| `processes` | {'int': 7234} |
| `pssFallbackProcesses` | {'int': 7234} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7234} |
| `boundedLogPssKb` | {'int': 7234} |
| `boxNodeOtherPssKb` | {'int': 7234} |
| `cookiePersistPssKb` | {'int': 7234} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7234} |
| `execDaemonWindowProcesses` | {'int': 7234} |
| `execDaemonWindowPssKb` | {'int': 7234} |
| `kind` | {'str': 7234} |
| `playwrightServerPssKb` | {'int': 7234} |
| `playwrightWorkerPssKb` | {'int': 7234} |
| `sandHostPssKb` | {'int': 7234} |
| `sessionSyncPssKb` | {'int': 7234} |
| `supervisorPssKb` | {'int': 7234} |
| `uaGovernorPssKb` | {'int': 7234} |
| `unrecognizedNodeProcesses` | {'int': 7234} |
| `unrecognizedNodePssKb` | {'int': 7234} |
| `webBotAuthPssKb` | {'int': 7234} |
| `windowRouterPssKb` | {'int': 7234} |
| `xfcePanelPssKb` | {'int': 7234} |
| `xvfbPssKb` | {'int': 7234} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1600} |
| `kind` | {'str': 1600} |
| `source` | {'str': 1600} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7234 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
