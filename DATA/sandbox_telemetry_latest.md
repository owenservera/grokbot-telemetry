# sandbox_telemetry_parse — 2026-12-15 03:13:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2187197 lines=4806
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2135 |
| `process_role_sample` | 2135 |
| `store_fuse_start` | 528 |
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
| `chromeBrowserPssKb` | {'int': 2135} |
| `chromeGpuPssKb` | {'int': 2135} |
| `chromeOtherPssKb` | {'int': 2135} |
| `chromeProcesses` | {'int': 2135} |
| `chromeProfiles` | {'int': 2135} |
| `chromeRendererMaxPssKb` | {'int': 2135} |
| `chromeRendererPssKb` | {'int': 2135} |
| `chromeRenderers` | {'int': 2135} |
| `chromeTabs` | {'int': 2135} |
| `chromeTabsProbedProfiles` | {'int': 2135} |
| `chromeUtilityPssKb` | {'int': 2135} |
| `desktopPssKb` | {'int': 2135} |
| `hostPssKb` | {'int': 2135} |
| `kind` | {'str': 2135} |
| `memAvailableKb` | {'int': 2135} |
| `memTotalKb` | {'int': 2135} |
| `otherPssKb` | {'int': 2135} |
| `processes` | {'int': 2135} |
| `pssFallbackProcesses` | {'int': 2135} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2135} |
| `boundedLogPssKb` | {'int': 2135} |
| `boxNodeOtherPssKb` | {'int': 2135} |
| `cookiePersistPssKb` | {'int': 2135} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2135} |
| `execDaemonWindowProcesses` | {'int': 2135} |
| `execDaemonWindowPssKb` | {'int': 2135} |
| `kind` | {'str': 2135} |
| `playwrightServerPssKb` | {'int': 2135} |
| `playwrightWorkerPssKb` | {'int': 2135} |
| `sandHostPssKb` | {'int': 2135} |
| `sessionSyncPssKb` | {'int': 2135} |
| `supervisorPssKb` | {'int': 2135} |
| `uaGovernorPssKb` | {'int': 2135} |
| `unrecognizedNodeProcesses` | {'int': 2135} |
| `unrecognizedNodePssKb` | {'int': 2135} |
| `webBotAuthPssKb` | {'int': 2135} |
| `windowRouterPssKb` | {'int': 2135} |
| `xfcePanelPssKb` | {'int': 2135} |
| `xvfbPssKb` | {'int': 2135} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 528} |
| `kind` | {'str': 528} |
| `source` | {'str': 528} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2135 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
