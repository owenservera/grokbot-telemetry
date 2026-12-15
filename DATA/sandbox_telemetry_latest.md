# sandbox_telemetry_parse — 2026-12-15 15:56:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2736285 lines=6002
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2669 |
| `process_role_sample` | 2669 |
| `store_fuse_start` | 656 |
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
| `chromeBrowserPssKb` | {'int': 2669} |
| `chromeGpuPssKb` | {'int': 2669} |
| `chromeOtherPssKb` | {'int': 2669} |
| `chromeProcesses` | {'int': 2669} |
| `chromeProfiles` | {'int': 2669} |
| `chromeRendererMaxPssKb` | {'int': 2669} |
| `chromeRendererPssKb` | {'int': 2669} |
| `chromeRenderers` | {'int': 2669} |
| `chromeTabs` | {'int': 2669} |
| `chromeTabsProbedProfiles` | {'int': 2669} |
| `chromeUtilityPssKb` | {'int': 2669} |
| `desktopPssKb` | {'int': 2669} |
| `hostPssKb` | {'int': 2669} |
| `kind` | {'str': 2669} |
| `memAvailableKb` | {'int': 2669} |
| `memTotalKb` | {'int': 2669} |
| `otherPssKb` | {'int': 2669} |
| `processes` | {'int': 2669} |
| `pssFallbackProcesses` | {'int': 2669} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2669} |
| `boundedLogPssKb` | {'int': 2669} |
| `boxNodeOtherPssKb` | {'int': 2669} |
| `cookiePersistPssKb` | {'int': 2669} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2669} |
| `execDaemonWindowProcesses` | {'int': 2669} |
| `execDaemonWindowPssKb` | {'int': 2669} |
| `kind` | {'str': 2669} |
| `playwrightServerPssKb` | {'int': 2669} |
| `playwrightWorkerPssKb` | {'int': 2669} |
| `sandHostPssKb` | {'int': 2669} |
| `sessionSyncPssKb` | {'int': 2669} |
| `supervisorPssKb` | {'int': 2669} |
| `uaGovernorPssKb` | {'int': 2669} |
| `unrecognizedNodeProcesses` | {'int': 2669} |
| `unrecognizedNodePssKb` | {'int': 2669} |
| `webBotAuthPssKb` | {'int': 2669} |
| `windowRouterPssKb` | {'int': 2669} |
| `xfcePanelPssKb` | {'int': 2669} |
| `xvfbPssKb` | {'int': 2669} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 656} |
| `kind` | {'str': 656} |
| `source` | {'str': 656} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2669 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
