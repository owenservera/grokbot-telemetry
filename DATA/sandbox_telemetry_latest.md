# sandbox_telemetry_parse — 2026-12-22 17:55:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7777633 lines=16871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7588 |
| `process_role_sample` | 7588 |
| `store_fuse_start` | 1683 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7588} |
| `chromeGpuPssKb` | {'int': 7588} |
| `chromeOtherPssKb` | {'int': 7588} |
| `chromeProcesses` | {'int': 7588} |
| `chromeProfiles` | {'int': 7588} |
| `chromeRendererMaxPssKb` | {'int': 7588} |
| `chromeRendererPssKb` | {'int': 7588} |
| `chromeRenderers` | {'int': 7588} |
| `chromeTabs` | {'int': 7588} |
| `chromeTabsProbedProfiles` | {'int': 7588} |
| `chromeUtilityPssKb` | {'int': 7588} |
| `desktopPssKb` | {'int': 7588} |
| `hostPssKb` | {'int': 7588} |
| `kind` | {'str': 7588} |
| `memAvailableKb` | {'int': 7588} |
| `memTotalKb` | {'int': 7588} |
| `otherPssKb` | {'int': 7588} |
| `processes` | {'int': 7588} |
| `pssFallbackProcesses` | {'int': 7588} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7588} |
| `boundedLogPssKb` | {'int': 7588} |
| `boxNodeOtherPssKb` | {'int': 7588} |
| `cookiePersistPssKb` | {'int': 7588} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7588} |
| `execDaemonWindowProcesses` | {'int': 7588} |
| `execDaemonWindowPssKb` | {'int': 7588} |
| `kind` | {'str': 7588} |
| `playwrightServerPssKb` | {'int': 7588} |
| `playwrightWorkerPssKb` | {'int': 7588} |
| `sandHostPssKb` | {'int': 7588} |
| `sessionSyncPssKb` | {'int': 7588} |
| `supervisorPssKb` | {'int': 7588} |
| `uaGovernorPssKb` | {'int': 7588} |
| `unrecognizedNodeProcesses` | {'int': 7588} |
| `unrecognizedNodePssKb` | {'int': 7588} |
| `webBotAuthPssKb` | {'int': 7588} |
| `windowRouterPssKb` | {'int': 7588} |
| `xfcePanelPssKb` | {'int': 7588} |
| `xvfbPssKb` | {'int': 7588} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1683} |
| `kind` | {'str': 1683} |
| `source` | {'str': 1683} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7588 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
