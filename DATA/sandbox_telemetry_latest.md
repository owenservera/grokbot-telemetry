# sandbox_telemetry_parse — 2026-12-23 07:21:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8346422 lines=18093
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8142 |
| `process_role_sample` | 8142 |
| `store_fuse_start` | 1797 |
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
| `chromeBrowserPssKb` | {'int': 8142} |
| `chromeGpuPssKb` | {'int': 8142} |
| `chromeOtherPssKb` | {'int': 8142} |
| `chromeProcesses` | {'int': 8142} |
| `chromeProfiles` | {'int': 8142} |
| `chromeRendererMaxPssKb` | {'int': 8142} |
| `chromeRendererPssKb` | {'int': 8142} |
| `chromeRenderers` | {'int': 8142} |
| `chromeTabs` | {'int': 8142} |
| `chromeTabsProbedProfiles` | {'int': 8142} |
| `chromeUtilityPssKb` | {'int': 8142} |
| `desktopPssKb` | {'int': 8142} |
| `hostPssKb` | {'int': 8142} |
| `kind` | {'str': 8142} |
| `memAvailableKb` | {'int': 8142} |
| `memTotalKb` | {'int': 8142} |
| `otherPssKb` | {'int': 8142} |
| `processes` | {'int': 8142} |
| `pssFallbackProcesses` | {'int': 8142} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8142} |
| `boundedLogPssKb` | {'int': 8142} |
| `boxNodeOtherPssKb` | {'int': 8142} |
| `cookiePersistPssKb` | {'int': 8142} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8142} |
| `execDaemonWindowProcesses` | {'int': 8142} |
| `execDaemonWindowPssKb` | {'int': 8142} |
| `kind` | {'str': 8142} |
| `playwrightServerPssKb` | {'int': 8142} |
| `playwrightWorkerPssKb` | {'int': 8142} |
| `sandHostPssKb` | {'int': 8142} |
| `sessionSyncPssKb` | {'int': 8142} |
| `supervisorPssKb` | {'int': 8142} |
| `uaGovernorPssKb` | {'int': 8142} |
| `unrecognizedNodeProcesses` | {'int': 8142} |
| `unrecognizedNodePssKb` | {'int': 8142} |
| `webBotAuthPssKb` | {'int': 8142} |
| `windowRouterPssKb` | {'int': 8142} |
| `xfcePanelPssKb` | {'int': 8142} |
| `xvfbPssKb` | {'int': 8142} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1797} |
| `kind` | {'str': 1797} |
| `source` | {'str': 1797} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8142 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
