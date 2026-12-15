# sandbox_telemetry_parse — 2026-12-15 19:36:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2891910 lines=6343
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2820 |
| `process_role_sample` | 2820 |
| `store_fuse_start` | 693 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2820} |
| `chromeGpuPssKb` | {'int': 2820} |
| `chromeOtherPssKb` | {'int': 2820} |
| `chromeProcesses` | {'int': 2820} |
| `chromeProfiles` | {'int': 2820} |
| `chromeRendererMaxPssKb` | {'int': 2820} |
| `chromeRendererPssKb` | {'int': 2820} |
| `chromeRenderers` | {'int': 2820} |
| `chromeTabs` | {'int': 2820} |
| `chromeTabsProbedProfiles` | {'int': 2820} |
| `chromeUtilityPssKb` | {'int': 2820} |
| `desktopPssKb` | {'int': 2820} |
| `hostPssKb` | {'int': 2820} |
| `kind` | {'str': 2820} |
| `memAvailableKb` | {'int': 2820} |
| `memTotalKb` | {'int': 2820} |
| `otherPssKb` | {'int': 2820} |
| `processes` | {'int': 2820} |
| `pssFallbackProcesses` | {'int': 2820} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2820} |
| `boundedLogPssKb` | {'int': 2820} |
| `boxNodeOtherPssKb` | {'int': 2820} |
| `cookiePersistPssKb` | {'int': 2820} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2820} |
| `execDaemonWindowProcesses` | {'int': 2820} |
| `execDaemonWindowPssKb` | {'int': 2820} |
| `kind` | {'str': 2820} |
| `playwrightServerPssKb` | {'int': 2820} |
| `playwrightWorkerPssKb` | {'int': 2820} |
| `sandHostPssKb` | {'int': 2820} |
| `sessionSyncPssKb` | {'int': 2820} |
| `supervisorPssKb` | {'int': 2820} |
| `uaGovernorPssKb` | {'int': 2820} |
| `unrecognizedNodeProcesses` | {'int': 2820} |
| `unrecognizedNodePssKb` | {'int': 2820} |
| `webBotAuthPssKb` | {'int': 2820} |
| `windowRouterPssKb` | {'int': 2820} |
| `xfcePanelPssKb` | {'int': 2820} |
| `xvfbPssKb` | {'int': 2820} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 693} |
| `kind` | {'str': 693} |
| `source` | {'str': 693} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2820 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
