# sandbox_telemetry_parse — 2026-12-21 14:34:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6633208 lines=14391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6471 |
| `process_role_sample` | 6471 |
| `store_fuse_start` | 1437 |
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
| `chromeBrowserPssKb` | {'int': 6471} |
| `chromeGpuPssKb` | {'int': 6471} |
| `chromeOtherPssKb` | {'int': 6471} |
| `chromeProcesses` | {'int': 6471} |
| `chromeProfiles` | {'int': 6471} |
| `chromeRendererMaxPssKb` | {'int': 6471} |
| `chromeRendererPssKb` | {'int': 6471} |
| `chromeRenderers` | {'int': 6471} |
| `chromeTabs` | {'int': 6471} |
| `chromeTabsProbedProfiles` | {'int': 6471} |
| `chromeUtilityPssKb` | {'int': 6471} |
| `desktopPssKb` | {'int': 6471} |
| `hostPssKb` | {'int': 6471} |
| `kind` | {'str': 6471} |
| `memAvailableKb` | {'int': 6471} |
| `memTotalKb` | {'int': 6471} |
| `otherPssKb` | {'int': 6471} |
| `processes` | {'int': 6471} |
| `pssFallbackProcesses` | {'int': 6471} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6471} |
| `boundedLogPssKb` | {'int': 6471} |
| `boxNodeOtherPssKb` | {'int': 6471} |
| `cookiePersistPssKb` | {'int': 6471} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6471} |
| `execDaemonWindowProcesses` | {'int': 6471} |
| `execDaemonWindowPssKb` | {'int': 6471} |
| `kind` | {'str': 6471} |
| `playwrightServerPssKb` | {'int': 6471} |
| `playwrightWorkerPssKb` | {'int': 6471} |
| `sandHostPssKb` | {'int': 6471} |
| `sessionSyncPssKb` | {'int': 6471} |
| `supervisorPssKb` | {'int': 6471} |
| `uaGovernorPssKb` | {'int': 6471} |
| `unrecognizedNodeProcesses` | {'int': 6471} |
| `unrecognizedNodePssKb` | {'int': 6471} |
| `webBotAuthPssKb` | {'int': 6471} |
| `windowRouterPssKb` | {'int': 6471} |
| `xfcePanelPssKb` | {'int': 6471} |
| `xvfbPssKb` | {'int': 6471} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1437} |
| `kind` | {'str': 1437} |
| `source` | {'str': 1437} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6471 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
