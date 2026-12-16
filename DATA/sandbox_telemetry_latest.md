# sandbox_telemetry_parse — 2026-12-16 11:51:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3596319 lines=7857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3506 |
| `process_role_sample` | 3506 |
| `store_fuse_start` | 835 |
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
| `chromeBrowserPssKb` | {'int': 3506} |
| `chromeGpuPssKb` | {'int': 3506} |
| `chromeOtherPssKb` | {'int': 3506} |
| `chromeProcesses` | {'int': 3506} |
| `chromeProfiles` | {'int': 3506} |
| `chromeRendererMaxPssKb` | {'int': 3506} |
| `chromeRendererPssKb` | {'int': 3506} |
| `chromeRenderers` | {'int': 3506} |
| `chromeTabs` | {'int': 3506} |
| `chromeTabsProbedProfiles` | {'int': 3506} |
| `chromeUtilityPssKb` | {'int': 3506} |
| `desktopPssKb` | {'int': 3506} |
| `hostPssKb` | {'int': 3506} |
| `kind` | {'str': 3506} |
| `memAvailableKb` | {'int': 3506} |
| `memTotalKb` | {'int': 3506} |
| `otherPssKb` | {'int': 3506} |
| `processes` | {'int': 3506} |
| `pssFallbackProcesses` | {'int': 3506} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3506} |
| `boundedLogPssKb` | {'int': 3506} |
| `boxNodeOtherPssKb` | {'int': 3506} |
| `cookiePersistPssKb` | {'int': 3506} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3506} |
| `execDaemonWindowProcesses` | {'int': 3506} |
| `execDaemonWindowPssKb` | {'int': 3506} |
| `kind` | {'str': 3506} |
| `playwrightServerPssKb` | {'int': 3506} |
| `playwrightWorkerPssKb` | {'int': 3506} |
| `sandHostPssKb` | {'int': 3506} |
| `sessionSyncPssKb` | {'int': 3506} |
| `supervisorPssKb` | {'int': 3506} |
| `uaGovernorPssKb` | {'int': 3506} |
| `unrecognizedNodeProcesses` | {'int': 3506} |
| `unrecognizedNodePssKb` | {'int': 3506} |
| `webBotAuthPssKb` | {'int': 3506} |
| `windowRouterPssKb` | {'int': 3506} |
| `xfcePanelPssKb` | {'int': 3506} |
| `xvfbPssKb` | {'int': 3506} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 835} |
| `kind` | {'str': 835} |
| `source` | {'str': 835} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3506 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
