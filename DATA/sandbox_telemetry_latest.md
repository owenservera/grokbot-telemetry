# sandbox_telemetry_parse — 2026-12-22 18:47:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7809656 lines=16942
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7619 |
| `process_role_sample` | 7619 |
| `store_fuse_start` | 1692 |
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
| `chromeBrowserPssKb` | {'int': 7619} |
| `chromeGpuPssKb` | {'int': 7619} |
| `chromeOtherPssKb` | {'int': 7619} |
| `chromeProcesses` | {'int': 7619} |
| `chromeProfiles` | {'int': 7619} |
| `chromeRendererMaxPssKb` | {'int': 7619} |
| `chromeRendererPssKb` | {'int': 7619} |
| `chromeRenderers` | {'int': 7619} |
| `chromeTabs` | {'int': 7619} |
| `chromeTabsProbedProfiles` | {'int': 7619} |
| `chromeUtilityPssKb` | {'int': 7619} |
| `desktopPssKb` | {'int': 7619} |
| `hostPssKb` | {'int': 7619} |
| `kind` | {'str': 7619} |
| `memAvailableKb` | {'int': 7619} |
| `memTotalKb` | {'int': 7619} |
| `otherPssKb` | {'int': 7619} |
| `processes` | {'int': 7619} |
| `pssFallbackProcesses` | {'int': 7619} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7619} |
| `boundedLogPssKb` | {'int': 7619} |
| `boxNodeOtherPssKb` | {'int': 7619} |
| `cookiePersistPssKb` | {'int': 7619} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7619} |
| `execDaemonWindowProcesses` | {'int': 7619} |
| `execDaemonWindowPssKb` | {'int': 7619} |
| `kind` | {'str': 7619} |
| `playwrightServerPssKb` | {'int': 7619} |
| `playwrightWorkerPssKb` | {'int': 7619} |
| `sandHostPssKb` | {'int': 7619} |
| `sessionSyncPssKb` | {'int': 7619} |
| `supervisorPssKb` | {'int': 7619} |
| `uaGovernorPssKb` | {'int': 7619} |
| `unrecognizedNodeProcesses` | {'int': 7619} |
| `unrecognizedNodePssKb` | {'int': 7619} |
| `webBotAuthPssKb` | {'int': 7619} |
| `windowRouterPssKb` | {'int': 7619} |
| `xfcePanelPssKb` | {'int': 7619} |
| `xvfbPssKb` | {'int': 7619} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1692} |
| `kind` | {'str': 1692} |
| `source` | {'str': 1692} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7619 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
