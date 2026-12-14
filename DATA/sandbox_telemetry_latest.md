# sandbox_telemetry_parse — 2026-12-14 22:45:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1991714 lines=4390
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1944 |
| `process_role_sample` | 1944 |
| `store_fuse_start` | 494 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1944} |
| `chromeGpuPssKb` | {'int': 1944} |
| `chromeOtherPssKb` | {'int': 1944} |
| `chromeProcesses` | {'int': 1944} |
| `chromeProfiles` | {'int': 1944} |
| `chromeRendererMaxPssKb` | {'int': 1944} |
| `chromeRendererPssKb` | {'int': 1944} |
| `chromeRenderers` | {'int': 1944} |
| `chromeTabs` | {'int': 1944} |
| `chromeTabsProbedProfiles` | {'int': 1944} |
| `chromeUtilityPssKb` | {'int': 1944} |
| `desktopPssKb` | {'int': 1944} |
| `hostPssKb` | {'int': 1944} |
| `kind` | {'str': 1944} |
| `memAvailableKb` | {'int': 1944} |
| `memTotalKb` | {'int': 1944} |
| `otherPssKb` | {'int': 1944} |
| `processes` | {'int': 1944} |
| `pssFallbackProcesses` | {'int': 1944} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1944} |
| `boundedLogPssKb` | {'int': 1944} |
| `boxNodeOtherPssKb` | {'int': 1944} |
| `cookiePersistPssKb` | {'int': 1944} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1944} |
| `execDaemonWindowProcesses` | {'int': 1944} |
| `execDaemonWindowPssKb` | {'int': 1944} |
| `kind` | {'str': 1944} |
| `playwrightServerPssKb` | {'int': 1944} |
| `playwrightWorkerPssKb` | {'int': 1944} |
| `sandHostPssKb` | {'int': 1944} |
| `sessionSyncPssKb` | {'int': 1944} |
| `supervisorPssKb` | {'int': 1944} |
| `uaGovernorPssKb` | {'int': 1944} |
| `unrecognizedNodeProcesses` | {'int': 1944} |
| `unrecognizedNodePssKb` | {'int': 1944} |
| `webBotAuthPssKb` | {'int': 1944} |
| `windowRouterPssKb` | {'int': 1944} |
| `xfcePanelPssKb` | {'int': 1944} |
| `xvfbPssKb` | {'int': 1944} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 494} |
| `kind` | {'str': 494} |
| `source` | {'str': 494} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1944 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
