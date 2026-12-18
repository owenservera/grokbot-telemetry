# sandbox_telemetry_parse — 2026-12-18 11:54:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5778730 lines=12531
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5636 |
| `process_role_sample` | 5636 |
| `store_fuse_start` | 1249 |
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
| `chromeBrowserPssKb` | {'int': 5636} |
| `chromeGpuPssKb` | {'int': 5636} |
| `chromeOtherPssKb` | {'int': 5636} |
| `chromeProcesses` | {'int': 5636} |
| `chromeProfiles` | {'int': 5636} |
| `chromeRendererMaxPssKb` | {'int': 5636} |
| `chromeRendererPssKb` | {'int': 5636} |
| `chromeRenderers` | {'int': 5636} |
| `chromeTabs` | {'int': 5636} |
| `chromeTabsProbedProfiles` | {'int': 5636} |
| `chromeUtilityPssKb` | {'int': 5636} |
| `desktopPssKb` | {'int': 5636} |
| `hostPssKb` | {'int': 5636} |
| `kind` | {'str': 5636} |
| `memAvailableKb` | {'int': 5636} |
| `memTotalKb` | {'int': 5636} |
| `otherPssKb` | {'int': 5636} |
| `processes` | {'int': 5636} |
| `pssFallbackProcesses` | {'int': 5636} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5636} |
| `boundedLogPssKb` | {'int': 5636} |
| `boxNodeOtherPssKb` | {'int': 5636} |
| `cookiePersistPssKb` | {'int': 5636} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5636} |
| `execDaemonWindowProcesses` | {'int': 5636} |
| `execDaemonWindowPssKb` | {'int': 5636} |
| `kind` | {'str': 5636} |
| `playwrightServerPssKb` | {'int': 5636} |
| `playwrightWorkerPssKb` | {'int': 5636} |
| `sandHostPssKb` | {'int': 5636} |
| `sessionSyncPssKb` | {'int': 5636} |
| `supervisorPssKb` | {'int': 5636} |
| `uaGovernorPssKb` | {'int': 5636} |
| `unrecognizedNodeProcesses` | {'int': 5636} |
| `unrecognizedNodePssKb` | {'int': 5636} |
| `webBotAuthPssKb` | {'int': 5636} |
| `windowRouterPssKb` | {'int': 5636} |
| `xfcePanelPssKb` | {'int': 5636} |
| `xvfbPssKb` | {'int': 5636} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1249} |
| `kind` | {'str': 1249} |
| `source` | {'str': 1249} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5636 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
