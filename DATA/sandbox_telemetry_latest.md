# sandbox_telemetry_parse — 2026-12-15 16:55:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2774667 lines=6089
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2706 |
| `process_role_sample` | 2706 |
| `store_fuse_start` | 667 |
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
| `chromeBrowserPssKb` | {'int': 2706} |
| `chromeGpuPssKb` | {'int': 2706} |
| `chromeOtherPssKb` | {'int': 2706} |
| `chromeProcesses` | {'int': 2706} |
| `chromeProfiles` | {'int': 2706} |
| `chromeRendererMaxPssKb` | {'int': 2706} |
| `chromeRendererPssKb` | {'int': 2706} |
| `chromeRenderers` | {'int': 2706} |
| `chromeTabs` | {'int': 2706} |
| `chromeTabsProbedProfiles` | {'int': 2706} |
| `chromeUtilityPssKb` | {'int': 2706} |
| `desktopPssKb` | {'int': 2706} |
| `hostPssKb` | {'int': 2706} |
| `kind` | {'str': 2706} |
| `memAvailableKb` | {'int': 2706} |
| `memTotalKb` | {'int': 2706} |
| `otherPssKb` | {'int': 2706} |
| `processes` | {'int': 2706} |
| `pssFallbackProcesses` | {'int': 2706} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2706} |
| `boundedLogPssKb` | {'int': 2706} |
| `boxNodeOtherPssKb` | {'int': 2706} |
| `cookiePersistPssKb` | {'int': 2706} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2706} |
| `execDaemonWindowProcesses` | {'int': 2706} |
| `execDaemonWindowPssKb` | {'int': 2706} |
| `kind` | {'str': 2706} |
| `playwrightServerPssKb` | {'int': 2706} |
| `playwrightWorkerPssKb` | {'int': 2706} |
| `sandHostPssKb` | {'int': 2706} |
| `sessionSyncPssKb` | {'int': 2706} |
| `supervisorPssKb` | {'int': 2706} |
| `uaGovernorPssKb` | {'int': 2706} |
| `unrecognizedNodeProcesses` | {'int': 2706} |
| `unrecognizedNodePssKb` | {'int': 2706} |
| `webBotAuthPssKb` | {'int': 2706} |
| `windowRouterPssKb` | {'int': 2706} |
| `xfcePanelPssKb` | {'int': 2706} |
| `xvfbPssKb` | {'int': 2706} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 667} |
| `kind` | {'str': 667} |
| `source` | {'str': 667} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2706 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
