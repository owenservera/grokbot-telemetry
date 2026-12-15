# sandbox_telemetry_parse — 2026-12-15 20:02:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2911341 lines=6384
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2839 |
| `process_role_sample` | 2839 |
| `store_fuse_start` | 696 |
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
| `chromeBrowserPssKb` | {'int': 2839} |
| `chromeGpuPssKb` | {'int': 2839} |
| `chromeOtherPssKb` | {'int': 2839} |
| `chromeProcesses` | {'int': 2839} |
| `chromeProfiles` | {'int': 2839} |
| `chromeRendererMaxPssKb` | {'int': 2839} |
| `chromeRendererPssKb` | {'int': 2839} |
| `chromeRenderers` | {'int': 2839} |
| `chromeTabs` | {'int': 2839} |
| `chromeTabsProbedProfiles` | {'int': 2839} |
| `chromeUtilityPssKb` | {'int': 2839} |
| `desktopPssKb` | {'int': 2839} |
| `hostPssKb` | {'int': 2839} |
| `kind` | {'str': 2839} |
| `memAvailableKb` | {'int': 2839} |
| `memTotalKb` | {'int': 2839} |
| `otherPssKb` | {'int': 2839} |
| `processes` | {'int': 2839} |
| `pssFallbackProcesses` | {'int': 2839} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2839} |
| `boundedLogPssKb` | {'int': 2839} |
| `boxNodeOtherPssKb` | {'int': 2839} |
| `cookiePersistPssKb` | {'int': 2839} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2839} |
| `execDaemonWindowProcesses` | {'int': 2839} |
| `execDaemonWindowPssKb` | {'int': 2839} |
| `kind` | {'str': 2839} |
| `playwrightServerPssKb` | {'int': 2839} |
| `playwrightWorkerPssKb` | {'int': 2839} |
| `sandHostPssKb` | {'int': 2839} |
| `sessionSyncPssKb` | {'int': 2839} |
| `supervisorPssKb` | {'int': 2839} |
| `uaGovernorPssKb` | {'int': 2839} |
| `unrecognizedNodeProcesses` | {'int': 2839} |
| `unrecognizedNodePssKb` | {'int': 2839} |
| `webBotAuthPssKb` | {'int': 2839} |
| `windowRouterPssKb` | {'int': 2839} |
| `xfcePanelPssKb` | {'int': 2839} |
| `xvfbPssKb` | {'int': 2839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 696} |
| `kind` | {'str': 696} |
| `source` | {'str': 696} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2839 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
