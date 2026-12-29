# dotnet-
ScriptHookVDotNet3.dll
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;
using GTA;
using GTA.Math;
using GTA.UI;
using GTA.Native;

// ===========================================================================
// SimpleF1Menu - a minimal ScriptHookVDotNet (SHVDN3) menu mod.
//
// Press F1 in-game to open/close the menu.
// Use UP / DOWN arrows to move the selection, ENTER to pick, ESC to close.
//
// This does NOT depend on NativeUI or LemonUI, so it compiles and runs with
// nothing more than ScriptHookVDotNet3.dll. It draws its own simple on-screen
// list using GTA.UI, which keeps it lightweight and easy to extend.
// ===========================================================================
public class SimpleF1Menu : Script
{
    private bool menuOpen = false;
    private int selectedIndex = 0;

    // Add / rename / remove entries here. Each entry is just a label plus
    // the action it runs when selected.
    private readonly List<(string Label, Action Action)> menuItems;

    public SimpleF1Menu()
    {
        menuItems = new List<(string, Action)>
        {
            ("Heal Player", HealPlayer),
            ("Full Armor", GiveArmor),
            ("Repair Current Vehicle", RepairVehicle),
            ("Clear Wanted Level", ClearWantedLevel),
            ("Set Weather: Clear", () => SetWeather("CLEAR")),
            ("Set Weather: Rain", () => SetWeather("RAIN")),
            ("Set Time: Noon", () => SetTime(12, 0)),
            ("Set Time: Midnight", () => SetTime(0, 0)),
            ("Close Menu", () => menuOpen = false),
        };

        KeyDown += OnKeyDown;
        Tick += OnTick;
    }

    private void OnKeyDown(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.F1)
        {
            menuOpen = !menuOpen;
            selectedIndex = 0;
            return;
        }

        if (!menuOpen)
            return;

        switch (e.KeyCode)
        {
            case Keys.Up:
                selectedIndex--;
                if (selectedIndex < 0)
                    selectedIndex = menuItems.Count - 1;
                break;

            case Keys.Down:
                selectedIndex++;
                if (selectedIndex >= menuItems.Count)
                    selectedIndex = 0;
                break;

            case Keys.Enter:
                menuItems[selectedIndex].Action.Invoke();
                break;

            case Keys.Escape:
                menuOpen = false;
                break;
        }
    }

    private void OnTick(object sender, EventArgs e)
    {
        if (!menuOpen)
            return;

        // Disable in-game controls that would otherwise fight with menu input
        Game.DisableControlThisFrame(0, GTA.Control.FrontendUp);
        Game.DisableControlThisFrame(0, GTA.Control.FrontendDown);

        DrawMenu();
    }

    private void DrawMenu()
    {
        const float startX = 0.03f;
        const float startY = 0.25f;
        const float lineHeight = 0.035f;
        const float boxWidth = 0.22f;

        // Background box
        float boxHeight = lineHeight * (menuItems.Count + 1) + 0.02f;
        new ContainerElement(
            new PointF(startX * Screen.Width, (startY - 0.015f) * Screen.Height),
            new SizeF(boxWidth * Screen.Width, boxHeight * Screen.Height),
            Color.FromArgb(180, 0, 0, 0)
        ).Draw();

        // Title
        new TextElement(
            "~y~Simple Menu ~w~(F1 to close)",
            new PointF(startX * Screen.Width + 10, startY * Screen.Height),
            0.35f
        ).Draw();

        for (int i = 0; i < menuItems.Count; i++)
        {
            float y = (startY + lineHeight * (i + 1)) * Screen.Height;
            string prefix = (i == selectedIndex) ? "~g~> " : "   ";
            string color = (i == selectedIndex) ? "~g~" : "~w~";

            new TextElement(
                prefix + color + menuItems[i].Label,
                new PointF(startX * Screen.Width + 10, y),
                0.33f
            ).Draw();
        }
    }

    // ----------------------- Menu actions below -----------------------

    private void HealPlayer()
    {
        Game.Player.Character.Health = Game.Player.Character.MaxHealth;
        Notification.Show("~g~Health restored.");
    }

    private void GiveArmor()
    {
        Game.Player.Character.Armor = 100;
        Notification.Show("~g~Armor set to 100.");
    }

    private void RepairVehicle()
    {
        Vehicle veh = Game.Player.Character.CurrentVehicle;
        if (veh != null && veh.Exists())
        {
            veh.Repair();
            Notification.Show("~g~Vehicle repaired.");
        }
        else
        {
            Notification.Show("~r~You are not in a vehicle.");
        }
    }

    private void ClearWantedLevel()
    {
        Game.Player.WantedLevel = 0;
        Notification.Show("~g~Wanted level cleared.");
    }

    private void SetWeather(string weatherName)
    {
        Function.Call(Hash.SET_WEATHER_TYPE_NOW, weatherName);
        Notification.Show("~g~Weather set to " + weatherName + ".");
    }

    private void SetTime(int hour, int minute)
    {
        World.CurrentTimeOfDay = new TimeSpan(hour, minute, 0);
        Notification.Show($"~g~Time set to {hour:D2}:{minute:D2}.");
    }
}
