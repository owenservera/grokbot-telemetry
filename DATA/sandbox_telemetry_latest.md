# sandbox_telemetry_parse — 2026-12-15 18:38:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2853669 lines=6258
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2783 |
| `process_role_sample` | 2783 |
| `store_fuse_start` | 682 |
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
| `chromeBrowserPssKb` | {'int': 2783} |
| `chromeGpuPssKb` | {'int': 2783} |
| `chromeOtherPssKb` | {'int': 2783} |
| `chromeProcesses` | {'int': 2783} |
| `chromeProfiles` | {'int': 2783} |
| `chromeRendererMaxPssKb` | {'int': 2783} |
| `chromeRendererPssKb` | {'int': 2783} |
| `chromeRenderers` | {'int': 2783} |
| `chromeTabs` | {'int': 2783} |
| `chromeTabsProbedProfiles` | {'int': 2783} |
| `chromeUtilityPssKb` | {'int': 2783} |
| `desktopPssKb` | {'int': 2783} |
| `hostPssKb` | {'int': 2783} |
| `kind` | {'str': 2783} |
| `memAvailableKb` | {'int': 2783} |
| `memTotalKb` | {'int': 2783} |
| `otherPssKb` | {'int': 2783} |
| `processes` | {'int': 2783} |
| `pssFallbackProcesses` | {'int': 2783} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2783} |
| `boundedLogPssKb` | {'int': 2783} |
| `boxNodeOtherPssKb` | {'int': 2783} |
| `cookiePersistPssKb` | {'int': 2783} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2783} |
| `execDaemonWindowProcesses` | {'int': 2783} |
| `execDaemonWindowPssKb` | {'int': 2783} |
| `kind` | {'str': 2783} |
| `playwrightServerPssKb` | {'int': 2783} |
| `playwrightWorkerPssKb` | {'int': 2783} |
| `sandHostPssKb` | {'int': 2783} |
| `sessionSyncPssKb` | {'int': 2783} |
| `supervisorPssKb` | {'int': 2783} |
| `uaGovernorPssKb` | {'int': 2783} |
| `unrecognizedNodeProcesses` | {'int': 2783} |
| `unrecognizedNodePssKb` | {'int': 2783} |
| `webBotAuthPssKb` | {'int': 2783} |
| `windowRouterPssKb` | {'int': 2783} |
| `xfcePanelPssKb` | {'int': 2783} |
| `xvfbPssKb` | {'int': 2783} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 682} |
| `kind` | {'str': 682} |
| `source` | {'str': 682} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2783 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
