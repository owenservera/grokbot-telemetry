# sandbox_telemetry_parse — 2026-12-15 20:22:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2923770 lines=6412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2851 |
| `process_role_sample` | 2851 |
| `store_fuse_start` | 700 |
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
| `chromeBrowserPssKb` | {'int': 2851} |
| `chromeGpuPssKb` | {'int': 2851} |
| `chromeOtherPssKb` | {'int': 2851} |
| `chromeProcesses` | {'int': 2851} |
| `chromeProfiles` | {'int': 2851} |
| `chromeRendererMaxPssKb` | {'int': 2851} |
| `chromeRendererPssKb` | {'int': 2851} |
| `chromeRenderers` | {'int': 2851} |
| `chromeTabs` | {'int': 2851} |
| `chromeTabsProbedProfiles` | {'int': 2851} |
| `chromeUtilityPssKb` | {'int': 2851} |
| `desktopPssKb` | {'int': 2851} |
| `hostPssKb` | {'int': 2851} |
| `kind` | {'str': 2851} |
| `memAvailableKb` | {'int': 2851} |
| `memTotalKb` | {'int': 2851} |
| `otherPssKb` | {'int': 2851} |
| `processes` | {'int': 2851} |
| `pssFallbackProcesses` | {'int': 2851} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2851} |
| `boundedLogPssKb` | {'int': 2851} |
| `boxNodeOtherPssKb` | {'int': 2851} |
| `cookiePersistPssKb` | {'int': 2851} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2851} |
| `execDaemonWindowProcesses` | {'int': 2851} |
| `execDaemonWindowPssKb` | {'int': 2851} |
| `kind` | {'str': 2851} |
| `playwrightServerPssKb` | {'int': 2851} |
| `playwrightWorkerPssKb` | {'int': 2851} |
| `sandHostPssKb` | {'int': 2851} |
| `sessionSyncPssKb` | {'int': 2851} |
| `supervisorPssKb` | {'int': 2851} |
| `uaGovernorPssKb` | {'int': 2851} |
| `unrecognizedNodeProcesses` | {'int': 2851} |
| `unrecognizedNodePssKb` | {'int': 2851} |
| `webBotAuthPssKb` | {'int': 2851} |
| `windowRouterPssKb` | {'int': 2851} |
| `xfcePanelPssKb` | {'int': 2851} |
| `xvfbPssKb` | {'int': 2851} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 700} |
| `kind` | {'str': 700} |
| `source` | {'str': 700} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2851 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
