# sandbox_telemetry_parse — 2026-12-16 06:43:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3373852 lines=7383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3289 |
| `process_role_sample` | 3289 |
| `store_fuse_start` | 795 |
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
| `chromeBrowserPssKb` | {'int': 3289} |
| `chromeGpuPssKb` | {'int': 3289} |
| `chromeOtherPssKb` | {'int': 3289} |
| `chromeProcesses` | {'int': 3289} |
| `chromeProfiles` | {'int': 3289} |
| `chromeRendererMaxPssKb` | {'int': 3289} |
| `chromeRendererPssKb` | {'int': 3289} |
| `chromeRenderers` | {'int': 3289} |
| `chromeTabs` | {'int': 3289} |
| `chromeTabsProbedProfiles` | {'int': 3289} |
| `chromeUtilityPssKb` | {'int': 3289} |
| `desktopPssKb` | {'int': 3289} |
| `hostPssKb` | {'int': 3289} |
| `kind` | {'str': 3289} |
| `memAvailableKb` | {'int': 3289} |
| `memTotalKb` | {'int': 3289} |
| `otherPssKb` | {'int': 3289} |
| `processes` | {'int': 3289} |
| `pssFallbackProcesses` | {'int': 3289} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3289} |
| `boundedLogPssKb` | {'int': 3289} |
| `boxNodeOtherPssKb` | {'int': 3289} |
| `cookiePersistPssKb` | {'int': 3289} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3289} |
| `execDaemonWindowProcesses` | {'int': 3289} |
| `execDaemonWindowPssKb` | {'int': 3289} |
| `kind` | {'str': 3289} |
| `playwrightServerPssKb` | {'int': 3289} |
| `playwrightWorkerPssKb` | {'int': 3289} |
| `sandHostPssKb` | {'int': 3289} |
| `sessionSyncPssKb` | {'int': 3289} |
| `supervisorPssKb` | {'int': 3289} |
| `uaGovernorPssKb` | {'int': 3289} |
| `unrecognizedNodeProcesses` | {'int': 3289} |
| `unrecognizedNodePssKb` | {'int': 3289} |
| `webBotAuthPssKb` | {'int': 3289} |
| `windowRouterPssKb` | {'int': 3289} |
| `xfcePanelPssKb` | {'int': 3289} |
| `xvfbPssKb` | {'int': 3289} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 795} |
| `kind` | {'str': 795} |
| `source` | {'str': 795} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3289 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
