# sandbox_telemetry_parse — 2026-12-16 05:30:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3324412 lines=7275
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3241 |
| `process_role_sample` | 3241 |
| `store_fuse_start` | 783 |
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
| `chromeBrowserPssKb` | {'int': 3241} |
| `chromeGpuPssKb` | {'int': 3241} |
| `chromeOtherPssKb` | {'int': 3241} |
| `chromeProcesses` | {'int': 3241} |
| `chromeProfiles` | {'int': 3241} |
| `chromeRendererMaxPssKb` | {'int': 3241} |
| `chromeRendererPssKb` | {'int': 3241} |
| `chromeRenderers` | {'int': 3241} |
| `chromeTabs` | {'int': 3241} |
| `chromeTabsProbedProfiles` | {'int': 3241} |
| `chromeUtilityPssKb` | {'int': 3241} |
| `desktopPssKb` | {'int': 3241} |
| `hostPssKb` | {'int': 3241} |
| `kind` | {'str': 3241} |
| `memAvailableKb` | {'int': 3241} |
| `memTotalKb` | {'int': 3241} |
| `otherPssKb` | {'int': 3241} |
| `processes` | {'int': 3241} |
| `pssFallbackProcesses` | {'int': 3241} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3241} |
| `boundedLogPssKb` | {'int': 3241} |
| `boxNodeOtherPssKb` | {'int': 3241} |
| `cookiePersistPssKb` | {'int': 3241} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3241} |
| `execDaemonWindowProcesses` | {'int': 3241} |
| `execDaemonWindowPssKb` | {'int': 3241} |
| `kind` | {'str': 3241} |
| `playwrightServerPssKb` | {'int': 3241} |
| `playwrightWorkerPssKb` | {'int': 3241} |
| `sandHostPssKb` | {'int': 3241} |
| `sessionSyncPssKb` | {'int': 3241} |
| `supervisorPssKb` | {'int': 3241} |
| `uaGovernorPssKb` | {'int': 3241} |
| `unrecognizedNodeProcesses` | {'int': 3241} |
| `unrecognizedNodePssKb` | {'int': 3241} |
| `webBotAuthPssKb` | {'int': 3241} |
| `windowRouterPssKb` | {'int': 3241} |
| `xfcePanelPssKb` | {'int': 3241} |
| `xvfbPssKb` | {'int': 3241} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 783} |
| `kind` | {'str': 783} |
| `source` | {'str': 783} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3241 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
