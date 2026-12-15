# sandbox_telemetry_parse — 2026-12-15 13:53:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2647910 lines=5810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2583 |
| `process_role_sample` | 2583 |
| `store_fuse_start` | 636 |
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
| `chromeBrowserPssKb` | {'int': 2583} |
| `chromeGpuPssKb` | {'int': 2583} |
| `chromeOtherPssKb` | {'int': 2583} |
| `chromeProcesses` | {'int': 2583} |
| `chromeProfiles` | {'int': 2583} |
| `chromeRendererMaxPssKb` | {'int': 2583} |
| `chromeRendererPssKb` | {'int': 2583} |
| `chromeRenderers` | {'int': 2583} |
| `chromeTabs` | {'int': 2583} |
| `chromeTabsProbedProfiles` | {'int': 2583} |
| `chromeUtilityPssKb` | {'int': 2583} |
| `desktopPssKb` | {'int': 2583} |
| `hostPssKb` | {'int': 2583} |
| `kind` | {'str': 2583} |
| `memAvailableKb` | {'int': 2583} |
| `memTotalKb` | {'int': 2583} |
| `otherPssKb` | {'int': 2583} |
| `processes` | {'int': 2583} |
| `pssFallbackProcesses` | {'int': 2583} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2583} |
| `boundedLogPssKb` | {'int': 2583} |
| `boxNodeOtherPssKb` | {'int': 2583} |
| `cookiePersistPssKb` | {'int': 2583} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2583} |
| `execDaemonWindowProcesses` | {'int': 2583} |
| `execDaemonWindowPssKb` | {'int': 2583} |
| `kind` | {'str': 2583} |
| `playwrightServerPssKb` | {'int': 2583} |
| `playwrightWorkerPssKb` | {'int': 2583} |
| `sandHostPssKb` | {'int': 2583} |
| `sessionSyncPssKb` | {'int': 2583} |
| `supervisorPssKb` | {'int': 2583} |
| `uaGovernorPssKb` | {'int': 2583} |
| `unrecognizedNodeProcesses` | {'int': 2583} |
| `unrecognizedNodePssKb` | {'int': 2583} |
| `webBotAuthPssKb` | {'int': 2583} |
| `windowRouterPssKb` | {'int': 2583} |
| `xfcePanelPssKb` | {'int': 2583} |
| `xvfbPssKb` | {'int': 2583} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 636} |
| `kind` | {'str': 636} |
| `source` | {'str': 636} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2583 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
