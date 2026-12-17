# sandbox_telemetry_parse — 2026-12-17 09:39:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4611254 lines=10021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4496 |
| `process_role_sample` | 4496 |
| `store_fuse_start` | 1019 |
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
| `chromeBrowserPssKb` | {'int': 4496} |
| `chromeGpuPssKb` | {'int': 4496} |
| `chromeOtherPssKb` | {'int': 4496} |
| `chromeProcesses` | {'int': 4496} |
| `chromeProfiles` | {'int': 4496} |
| `chromeRendererMaxPssKb` | {'int': 4496} |
| `chromeRendererPssKb` | {'int': 4496} |
| `chromeRenderers` | {'int': 4496} |
| `chromeTabs` | {'int': 4496} |
| `chromeTabsProbedProfiles` | {'int': 4496} |
| `chromeUtilityPssKb` | {'int': 4496} |
| `desktopPssKb` | {'int': 4496} |
| `hostPssKb` | {'int': 4496} |
| `kind` | {'str': 4496} |
| `memAvailableKb` | {'int': 4496} |
| `memTotalKb` | {'int': 4496} |
| `otherPssKb` | {'int': 4496} |
| `processes` | {'int': 4496} |
| `pssFallbackProcesses` | {'int': 4496} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4496} |
| `boundedLogPssKb` | {'int': 4496} |
| `boxNodeOtherPssKb` | {'int': 4496} |
| `cookiePersistPssKb` | {'int': 4496} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4496} |
| `execDaemonWindowProcesses` | {'int': 4496} |
| `execDaemonWindowPssKb` | {'int': 4496} |
| `kind` | {'str': 4496} |
| `playwrightServerPssKb` | {'int': 4496} |
| `playwrightWorkerPssKb` | {'int': 4496} |
| `sandHostPssKb` | {'int': 4496} |
| `sessionSyncPssKb` | {'int': 4496} |
| `supervisorPssKb` | {'int': 4496} |
| `uaGovernorPssKb` | {'int': 4496} |
| `unrecognizedNodeProcesses` | {'int': 4496} |
| `unrecognizedNodePssKb` | {'int': 4496} |
| `webBotAuthPssKb` | {'int': 4496} |
| `windowRouterPssKb` | {'int': 4496} |
| `xfcePanelPssKb` | {'int': 4496} |
| `xvfbPssKb` | {'int': 4496} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1019} |
| `kind` | {'str': 1019} |
| `source` | {'str': 1019} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4496 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
