# sandbox_telemetry_parse — 2026-12-22 20:04:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7861050 lines=17053
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7669 |
| `process_role_sample` | 7669 |
| `store_fuse_start` | 1703 |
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
| `chromeBrowserPssKb` | {'int': 7669} |
| `chromeGpuPssKb` | {'int': 7669} |
| `chromeOtherPssKb` | {'int': 7669} |
| `chromeProcesses` | {'int': 7669} |
| `chromeProfiles` | {'int': 7669} |
| `chromeRendererMaxPssKb` | {'int': 7669} |
| `chromeRendererPssKb` | {'int': 7669} |
| `chromeRenderers` | {'int': 7669} |
| `chromeTabs` | {'int': 7669} |
| `chromeTabsProbedProfiles` | {'int': 7669} |
| `chromeUtilityPssKb` | {'int': 7669} |
| `desktopPssKb` | {'int': 7669} |
| `hostPssKb` | {'int': 7669} |
| `kind` | {'str': 7669} |
| `memAvailableKb` | {'int': 7669} |
| `memTotalKb` | {'int': 7669} |
| `otherPssKb` | {'int': 7669} |
| `processes` | {'int': 7669} |
| `pssFallbackProcesses` | {'int': 7669} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7669} |
| `boundedLogPssKb` | {'int': 7669} |
| `boxNodeOtherPssKb` | {'int': 7669} |
| `cookiePersistPssKb` | {'int': 7669} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7669} |
| `execDaemonWindowProcesses` | {'int': 7669} |
| `execDaemonWindowPssKb` | {'int': 7669} |
| `kind` | {'str': 7669} |
| `playwrightServerPssKb` | {'int': 7669} |
| `playwrightWorkerPssKb` | {'int': 7669} |
| `sandHostPssKb` | {'int': 7669} |
| `sessionSyncPssKb` | {'int': 7669} |
| `supervisorPssKb` | {'int': 7669} |
| `uaGovernorPssKb` | {'int': 7669} |
| `unrecognizedNodeProcesses` | {'int': 7669} |
| `unrecognizedNodePssKb` | {'int': 7669} |
| `webBotAuthPssKb` | {'int': 7669} |
| `windowRouterPssKb` | {'int': 7669} |
| `xfcePanelPssKb` | {'int': 7669} |
| `xvfbPssKb` | {'int': 7669} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1703} |
| `kind` | {'str': 1703} |
| `source` | {'str': 1703} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7669 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
