# sandbox_telemetry_parse — 2026-12-15 14:01:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2653112 lines=5822
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2588 |
| `process_role_sample` | 2588 |
| `store_fuse_start` | 638 |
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
| `chromeBrowserPssKb` | {'int': 2588} |
| `chromeGpuPssKb` | {'int': 2588} |
| `chromeOtherPssKb` | {'int': 2588} |
| `chromeProcesses` | {'int': 2588} |
| `chromeProfiles` | {'int': 2588} |
| `chromeRendererMaxPssKb` | {'int': 2588} |
| `chromeRendererPssKb` | {'int': 2588} |
| `chromeRenderers` | {'int': 2588} |
| `chromeTabs` | {'int': 2588} |
| `chromeTabsProbedProfiles` | {'int': 2588} |
| `chromeUtilityPssKb` | {'int': 2588} |
| `desktopPssKb` | {'int': 2588} |
| `hostPssKb` | {'int': 2588} |
| `kind` | {'str': 2588} |
| `memAvailableKb` | {'int': 2588} |
| `memTotalKb` | {'int': 2588} |
| `otherPssKb` | {'int': 2588} |
| `processes` | {'int': 2588} |
| `pssFallbackProcesses` | {'int': 2588} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2588} |
| `boundedLogPssKb` | {'int': 2588} |
| `boxNodeOtherPssKb` | {'int': 2588} |
| `cookiePersistPssKb` | {'int': 2588} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2588} |
| `execDaemonWindowProcesses` | {'int': 2588} |
| `execDaemonWindowPssKb` | {'int': 2588} |
| `kind` | {'str': 2588} |
| `playwrightServerPssKb` | {'int': 2588} |
| `playwrightWorkerPssKb` | {'int': 2588} |
| `sandHostPssKb` | {'int': 2588} |
| `sessionSyncPssKb` | {'int': 2588} |
| `supervisorPssKb` | {'int': 2588} |
| `uaGovernorPssKb` | {'int': 2588} |
| `unrecognizedNodeProcesses` | {'int': 2588} |
| `unrecognizedNodePssKb` | {'int': 2588} |
| `webBotAuthPssKb` | {'int': 2588} |
| `windowRouterPssKb` | {'int': 2588} |
| `xfcePanelPssKb` | {'int': 2588} |
| `xvfbPssKb` | {'int': 2588} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 638} |
| `kind` | {'str': 638} |
| `source` | {'str': 638} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2588 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
