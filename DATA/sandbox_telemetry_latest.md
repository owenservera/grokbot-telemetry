# sandbox_telemetry_parse — 2026-12-15 14:15:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2662424 lines=5843
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2597 |
| `process_role_sample` | 2597 |
| `store_fuse_start` | 641 |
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
| `chromeBrowserPssKb` | {'int': 2597} |
| `chromeGpuPssKb` | {'int': 2597} |
| `chromeOtherPssKb` | {'int': 2597} |
| `chromeProcesses` | {'int': 2597} |
| `chromeProfiles` | {'int': 2597} |
| `chromeRendererMaxPssKb` | {'int': 2597} |
| `chromeRendererPssKb` | {'int': 2597} |
| `chromeRenderers` | {'int': 2597} |
| `chromeTabs` | {'int': 2597} |
| `chromeTabsProbedProfiles` | {'int': 2597} |
| `chromeUtilityPssKb` | {'int': 2597} |
| `desktopPssKb` | {'int': 2597} |
| `hostPssKb` | {'int': 2597} |
| `kind` | {'str': 2597} |
| `memAvailableKb` | {'int': 2597} |
| `memTotalKb` | {'int': 2597} |
| `otherPssKb` | {'int': 2597} |
| `processes` | {'int': 2597} |
| `pssFallbackProcesses` | {'int': 2597} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2597} |
| `boundedLogPssKb` | {'int': 2597} |
| `boxNodeOtherPssKb` | {'int': 2597} |
| `cookiePersistPssKb` | {'int': 2597} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2597} |
| `execDaemonWindowProcesses` | {'int': 2597} |
| `execDaemonWindowPssKb` | {'int': 2597} |
| `kind` | {'str': 2597} |
| `playwrightServerPssKb` | {'int': 2597} |
| `playwrightWorkerPssKb` | {'int': 2597} |
| `sandHostPssKb` | {'int': 2597} |
| `sessionSyncPssKb` | {'int': 2597} |
| `supervisorPssKb` | {'int': 2597} |
| `uaGovernorPssKb` | {'int': 2597} |
| `unrecognizedNodeProcesses` | {'int': 2597} |
| `unrecognizedNodePssKb` | {'int': 2597} |
| `webBotAuthPssKb` | {'int': 2597} |
| `windowRouterPssKb` | {'int': 2597} |
| `xfcePanelPssKb` | {'int': 2597} |
| `xvfbPssKb` | {'int': 2597} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 641} |
| `kind` | {'str': 641} |
| `source` | {'str': 641} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2597 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
