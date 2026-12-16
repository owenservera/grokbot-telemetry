# sandbox_telemetry_parse — 2026-12-16 13:05:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3647787 lines=7969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3556 |
| `process_role_sample` | 3556 |
| `store_fuse_start` | 847 |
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
| `chromeBrowserPssKb` | {'int': 3556} |
| `chromeGpuPssKb` | {'int': 3556} |
| `chromeOtherPssKb` | {'int': 3556} |
| `chromeProcesses` | {'int': 3556} |
| `chromeProfiles` | {'int': 3556} |
| `chromeRendererMaxPssKb` | {'int': 3556} |
| `chromeRendererPssKb` | {'int': 3556} |
| `chromeRenderers` | {'int': 3556} |
| `chromeTabs` | {'int': 3556} |
| `chromeTabsProbedProfiles` | {'int': 3556} |
| `chromeUtilityPssKb` | {'int': 3556} |
| `desktopPssKb` | {'int': 3556} |
| `hostPssKb` | {'int': 3556} |
| `kind` | {'str': 3556} |
| `memAvailableKb` | {'int': 3556} |
| `memTotalKb` | {'int': 3556} |
| `otherPssKb` | {'int': 3556} |
| `processes` | {'int': 3556} |
| `pssFallbackProcesses` | {'int': 3556} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3556} |
| `boundedLogPssKb` | {'int': 3556} |
| `boxNodeOtherPssKb` | {'int': 3556} |
| `cookiePersistPssKb` | {'int': 3556} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3556} |
| `execDaemonWindowProcesses` | {'int': 3556} |
| `execDaemonWindowPssKb` | {'int': 3556} |
| `kind` | {'str': 3556} |
| `playwrightServerPssKb` | {'int': 3556} |
| `playwrightWorkerPssKb` | {'int': 3556} |
| `sandHostPssKb` | {'int': 3556} |
| `sessionSyncPssKb` | {'int': 3556} |
| `supervisorPssKb` | {'int': 3556} |
| `uaGovernorPssKb` | {'int': 3556} |
| `unrecognizedNodeProcesses` | {'int': 3556} |
| `unrecognizedNodePssKb` | {'int': 3556} |
| `webBotAuthPssKb` | {'int': 3556} |
| `windowRouterPssKb` | {'int': 3556} |
| `xfcePanelPssKb` | {'int': 3556} |
| `xvfbPssKb` | {'int': 3556} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 847} |
| `kind` | {'str': 847} |
| `source` | {'str': 847} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3556 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
